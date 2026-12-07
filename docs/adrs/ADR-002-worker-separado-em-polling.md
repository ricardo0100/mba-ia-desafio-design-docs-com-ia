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
4. **Instância única (single-worker):** os eventos são processados em ordem de `created_at`. Isso garante ordem **por `order_id`**, mas não ordem global ([09:12] Diego, [09:13] Larissa).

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

- Atende a meta de menos de 10s com folga ([09:09] Diego).
- O worker é isolado: reinícios e deploys da API não interrompem as entregas.
- Implementação simples, sem nova dependência, com o mesmo padrão de bootstrap e shutdown de `src/server.ts`.

### Negativas

- Consultas a cada 2s mesmo sem eventos geram carga de leitura constante no MySQL.
- Mais um processo para operar e monitorar em produção.
- A vazão fica limitada a um único worker.
- **Limitação conhecida:** a ordem só é garantida por `order_id` e só com single-worker ([09:13] Larissa). Os clientes não pediram ordem global ([09:14] Marcos).

### Trade-off

Aceita-se uma latência de até 2s e uma carga leve de polling em troca de simplicidade e de não depender de recursos que o MySQL não tem. A escala horizontal fica para depois, conscientemente.

## Referências

- Transcrição: [09:08]–[09:14], [09:28], [09:29]–[09:30]
- Código: `src/server.ts`, `src/config/database.ts`, `package.json`
- Relacionados: [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md)
