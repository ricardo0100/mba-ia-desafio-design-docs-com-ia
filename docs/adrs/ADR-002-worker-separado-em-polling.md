# ADR-002: Worker em processo separado, consumindo a outbox por polling de 2 segundos

- **Status:** Aceito
- **Data:** reunião técnica de quinta-feira, 09:00 (decidido às [09:10] e [09:11])
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **Consultados:** Marcos (PM)

## Contexto

Com a outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), alguém precisa ler os eventos pendentes e fazer as chamadas HTTP. Hoje a aplicação tem um único entry point: `src/server.ts` sobe a API Express, e os scripts `dev` e `start` do `package.json` apontam só para ele.

O requisito de negócio é entregar em menos de 10 segundos ([09:02] Marcos). O banco é MySQL, que não tem mecanismo nativo para avisar um processo externo de que uma linha foi inserida ([09:09] Diego).

## Decisão

1. **Polling em loop a cada 2 segundos:** o worker busca os eventos pendentes mais antigos, processa e marca o resultado ([09:09] Diego). A latência mínima de 2s no pior caso foi aceita ([09:10] Larissa, [09:10] Marcos).
2. **Processo separado da API**, com entry point próprio `src/worker.ts` (novo, a criar) e script `npm run worker` ([09:11] Larissa). A lógica de processamento fica dentro do módulo, em `src/modules/webhooks/webhook.processor.ts` (novo, a criar) ([09:28] Bruno).
3. **Mesmo banco e mesma stack, outro processo:** o worker usa a mesma `DATABASE_URL`, mas cria uma instância própria de `PrismaClient`, porque o client é por processo ([09:11] Diego, [09:30] Bruno). A fábrica `createPrismaClient()` de `src/config/database.ts` é reaproveitada.
4. **Instância única (single-worker):** os eventos são processados em ordem de `created_at`. Isso garante ordem **por `order_id`**, mas não ordem global ([09:12] Diego, [09:13] Larissa). Essa garantia vale para entregas sem falha (ver limitação de ordem com retentativa em Negativas).

## Alternativas consideradas

### A1. Trigger de banco ou notificação reativa, descartada

- **Prós:** menor latência, sem consultas vazias.
- **Contras:**
  - O MySQL não tem `LISTEN/NOTIFY` como o Postgres.
  - Um trigger só executa SQL e não avisa processo externo.
  - Para funcionar, seria preciso improvisar, por exemplo escrevendo em arquivo ou chamando um endpoint ([09:09] Diego).

### A2. Worker dentro do processo da API, descartada

- **Prós:** um único deploy, nenhum script novo.
- **Contras:**
  - Se a API reinicia, o worker morre junto ([09:11] Diego).
  - Disputa CPU e event loop com as requisições HTTP.

### A3. Vários workers em paralelo, adiada

- **Prós:** mais vazão.
- **Contras:**
  - Perde a ordem por pedido.
  - Exigiria particionar por `order_id` ou usar lock pessimista, que é "problema do futuro" ([09:13] Diego).

## Consequências

### Positivas

- Atende com folga a meta de menos de 10s ([09:09] Diego) na **primeira tentativa de entrega com o cliente disponível**. As retentativas seguem o backoff do [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md) e ficam fora dessa meta por definição.
- O worker é isolado: reinícios e deploys da API não interrompem as entregas.
- Implementação simples, sem nova dependência, com o mesmo padrão de bootstrap e shutdown de `src/server.ts`.

### Negativas

- Consultas a cada 2s mesmo sem eventos geram carga de leitura constante no MySQL.
- Mais um processo para operar e monitorar em produção.
- A vazão fica limitada a um único worker.
- **Limitação conhecida:** a ordem só é garantida por `order_id` e só com single-worker ([09:13] Larissa). Os clientes não pediram ordem global ([09:14] Marcos).
- **A retentativa quebra a ordem por pedido:** se um evento falha e é reagendado pelo backoff do [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md), o evento seguinte do mesmo pedido pode ser entregue antes dele. Exemplo: `PAID→PROCESSING` em retentativa e `PROCESSING→SHIPPED` entregue antes. A reunião não tratou desse cenário.
  - *Tratamento proposto (escolha do autor, não decidida na reunião):* aceitar e documentar. A garantia de ordem por pedido vale para entregas sem falha. O cliente consegue reconciliar pelos campos `from_status`, `to_status` e `timestamp` do payload ([09:43] Diego). Segurar os eventos seguintes do pedido enquanto um está em retentativa garantiria a ordem, mas poderia travar o pedido por até ~15h. O ponto fica como questão em aberto no RFC, para confirmação do time.
- **Um cliente lento pode atrasar os outros:** worker único ([09:12] Diego), leitura em lote por ordem de `created_at` ([09:08] Diego) e timeout de 10s por chamada ([09:42] Diego). Se os envios de um lote forem feitos um de cada vez, cada evento de um cliente lento ou fora do ar segura o lote por até 10s e atrasa os eventos de **outros** clientes. Exemplo: 5 eventos de um cliente indisponível na frente da fila atrasam os demais em cerca de 50s, estourando a meta de 10s. A reunião não tratou desse cenário. O caso crítico é o endpoint que aceita a conexão e não responde: uma conexão recusada falha na hora, e eventos já em retentativa saem do caminho pelo backoff.
  - *Mitigação proposta (escolha do autor, não decidida na reunião):* agrupar os eventos do lote por `webhook_id`. Grupos de endpoints diferentes são processados em paralelo, com um teto de concorrência. Dentro de cada grupo, o envio é sequencial e em ordem de `created_at`. Assim, um endpoint lento só atrasa os próprios eventos e cada endpoint recebe no máximo uma requisição por vez. A ordem por pedido continua preservada, porque cada linha da outbox pertence a um único webhook ([ADR-007](ADR-007-payload-snapshot-e-filtro-na-insercao.md)). A abordagem usa apenas recursos nativos do Node, sem infraestrutura ou biblioteca nova ([ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)). Os valores do teto de concorrência e do tamanho do lote ficam no FDD.
  - *Descartadas para esta mitigação:* reduzir o timeout (contradiz os 10s decididos em [09:42] Diego), vários workers (adiado em [09:13] Diego) e circuit breaker (mecanismo novo, não discutido; fica como evolução possível).
- Mesmo sem fila acumulada, o pior caso da primeira tentativa pode passar levemente de 10s: até 2s de espera pelo próximo ciclo de polling, somados ao tempo de resposta do cliente, que pode chegar ao timeout de 10s.

### Trade-off

Aceita-se uma latência de até 2s e uma carga leve de polling em troca de simplicidade e de não depender de recursos que o MySQL não tem. A escala horizontal fica para depois, conscientemente. Com um único worker, o isolamento entre clientes depende de como os envios do lote são feitos (ver Negativas).

## Referências

- Transcrição: [09:08]–[09:14], [09:28], [09:29]–[09:30], [09:42], [09:43]
- Código: `src/server.ts`, `src/config/database.ts`, `package.json`
- Relacionados: [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md), [ADR-007](ADR-007-payload-snapshot-e-filtro-na-insercao.md)
