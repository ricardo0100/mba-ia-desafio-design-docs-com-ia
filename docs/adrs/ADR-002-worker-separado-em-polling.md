# ADR-002: Worker em processo separado com polling de 2s e ordenação por order_id (single-worker)

**Data da decisão:** reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data de calendário)  
**Decisores:** Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. Segurança)  
**ADRs relacionados:**

- Depende de: [ADR-001](ADR-001-outbox-no-mysql.md) — Outbox transacional no MySQL dentro da transação de mudança de status
- Usado por: [ADR-003](ADR-003-retry-com-backoff-e-dlq.md) — Política de retry com backoff, dead-letter em tabela separada e replay administrativo
- Usado por: [ADR-006](ADR-006-contrato-http-do-webhook.md) — Contrato HTTP do webhook (payload enxuto, headers e timeout de 10s)
- Relacionado a: [ADR-007](ADR-007-reuso-dos-padroes-do-projeto.md) — Reuso dos padrões do projeto no módulo webhooks

> **Nota:** o módulo WEBHOOKS é **planejado** e ainda não existe no código. Afirmações sobre a reunião citam `[hh:mm] Nome` de [`TRANSCRICAO.md`](../../TRANSCRICAO.md); caminhos de arquivo citados existem no repositório, salvo quando marcados como "(planejado)".

## Status

Aceito. A decisão foi tomada na reunião técnica: "Vamos registrar isso como uma decisão. Worker em polling, 2s" [09:10] Larissa. O processo separado foi anotado [09:11] Larissa e a limitação de ordenação foi documentada [09:13] Larissa. O resumo final foi confirmado por Diego [09:49] Diego, Bruno [09:49] Bruno e Sofia [09:49] Sofia.

## Contexto

Três clientes B2B pediram notificação quando o status dos pedidos muda [09:00] Marcos. Para eles, "qualquer coisa abaixo de 10 segundos já é tempo real" [09:02] Marcos. A entrega não será síncrona dentro do service de orders [09:04] Bruno [09:06] Diego. Foi decidido o padrão outbox em MySQL [09:08] Larissa, em que um worker separado lê a tabela de outbox e dispara as chamadas HTTP [09:06] Diego. Esta decisão trata de como esse worker lê a outbox, onde ele executa e que garantia de ordem oferece. O formato da outbox em si pertence ao ADR de outbox transacional.

A outbox tem índice no campo de status (pendente, processando, falhou, entregue) e em `created_at`. O worker lê só os pendentes em lote pequeno, processa e marca como entregue [09:08] Diego. Bruno perguntou se um trigger de banco poderia tornar o fluxo mais reativo [09:09] Bruno. Diego respondeu que o MySQL não tem listener nativo como o NOTIFY/LISTEN do Postgres. Um trigger só executa SQL e não notifica processo externo, então avisar o worker exigiria "improvisar" algo como escrever em arquivo ou chamar um endpoint [09:09] Diego.

Sobre ordem de entrega, Larissa perguntou se o cliente recebe PAID, PROCESSING e SHIPPED na ordem certa quando as mudanças são rápidas [09:12] Larissa. Diego respondeu que, com um único worker processando por `created_at` da outbox, o cliente recebe em ordem. Com múltiplos workers em paralelo essa garantia se perderia [09:12] Diego. Marcos informou que os clientes "nunca pediram garantia de ordering global" e só querem saber se cada pedido mudou [09:14] Marcos.

## Fatores de Decisão

- Latência de entrega abaixo de 10 segundos, que os clientes consideram tempo real [09:02] Marcos.
- Sobreviver a reinícios da API: "se a API reinicia, perde o worker" [09:11] Diego.
- Evitar infraestrutura nova, pois o time é pequeno [09:07] Diego.
- Manter a ordem de eventos por pedido para o cliente [09:12] Diego.
- Reaproveitar o banco e a stack existentes: "mesmo banco, mesma stack" [09:11] Diego.

## Alternativas Consideradas

1. Worker separado com polling de 2 segundos e um único worker (escolhida).
2. Mecanismo reativo por trigger de banco ou notificação, em vez de polling.
3. Worker dentro da mesma instância da API.

O uso de múltiplos workers em paralelo foi mencionado como evolução futura, não como alternativa avaliada. Foi adiado por perder a ordenação [09:12] Diego e não gerou decisão [09:13] Diego.

## Decisão

Opção escolhida: worker em processo separado, com polling a cada 2 segundos e um único worker, porque atende o requisito de "abaixo de 10 segundos" sem infraestrutura adicional [09:09] Diego [09:10] Marcos.

- Polling em loop: a cada 2 segundos busca os eventos pendentes mais antigos, processa e marca [09:09] Diego. Larissa registrou que a latência mínima será de 2 segundos no pior caso e que isso foi aceito [09:10] Larissa. Marcos confirmou: "2 segundos serve, perfeito" [09:10] Marcos.
- Processo separado da API, "não dentro da mesma instância da API" [09:11] Diego. Será uma entry-point nova, análoga a `src/server.ts`: um `src/worker.ts` (novo) e um script "npm run worker" (novo) [09:11] Larissa. Continua sendo o mesmo banco e a mesma stack [09:11] Diego.
- Localização da lógica: `src/worker.ts` (novo) como entry separada, com a lógica de processamento dentro do módulo, em `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts` (novos) [09:28] Bruno. A reunião não escolheu entre os dois nomes.
- Conexão com o banco: o worker usa um `PrismaClient` separado. "PrismaClient é por processo", com a mesma `DATABASE_URL` e instância nova por ser outro processo Node [09:30] Bruno.
- Ordenação: com um único worker, o processamento segue `created_at` da outbox, o que dá ordenação implícita por `order_id` [09:12] Diego. Foi "documentada como limitação conhecida": não há garantia de ordenação global, só por `order_id` e enquanto houver um único worker [09:13] Larissa.

### Questões em aberto

- Tamanho do lote de leitura. Diego disse apenas "batch pequeno" [09:08] Diego, sem definir um valor.
- Como o estado "processando" evita que um evento seja lido duas vezes, e como recuperar eventos "processando" órfãos após queda ou reinício do worker. O estado existe na outbox [09:08] Diego, mas o comportamento no shutdown e a recuperação não foram discutidos.
- As chamadas HTTP de um lote são feitas uma de cada vez ou várias ao mesmo tempo dentro do mesmo processo? A reunião não definiu. Fazer em paralelo reduziria o bloqueio por cliente lento (ver Consequências negativas), mas precisa preservar a ordem por `order_id` [09:13] Larissa, por exemplo mantendo sequenciais os eventos de um mesmo pedido. Fica como questão para a revisão do RFC.
- Eventos posteriores de um pedido com evento em retry são retidos ou seguem normalmente? Ver questão correspondente no [ADR-003](ADR-003-retry-com-backoff-e-dlq.md).

## Prós e Contras das Alternativas

### Polling de 2s em worker separado e único (escolhida)

- Prós: atende o requisito de tempo real [09:09] Diego; sem nova infraestrutura [09:07] Diego; o worker sobrevive a reinícios da API [09:11] Diego; ordem por pedido preservada [09:12] Diego.
- Contras: latência de até 2 segundos [09:10] Larissa; não escala horizontalmente sem perder a ordem [09:12] Diego; sem garantia de ordenação global [09:13] Larissa.

### Trigger de banco ou notificação reativa (rejeitada)

- Prós: seria mais reativa [09:09] Bruno.
- Contras: o MySQL não tem listener nativo e o trigger não notifica processo externo, o que levaria a improvisos como escrever em arquivo ou chamar endpoint, algo "esquisito" [09:09] Diego.

### Worker dentro da instância da API (rejeitada)

- Prós: a transcrição não registra vantagens para esta opção.
- Contras: se a API reinicia, o worker é perdido [09:11] Diego.

## Consequências

### Positivas

- O intervalo de polling consome no máximo 2 segundos do orçamento de 10 segundos considerado "tempo real" [09:10] Larissa, [09:02] Marcos. Essa folga vale enquanto os endpoints dos clientes respondem rápido; com clientes lentos, ver a primeira consequência negativa.
- O ciclo de vida do worker fica independente da API, e o processo reaproveita o banco e a stack existentes [09:11] Diego.
- Cada cliente recebe os eventos de um mesmo pedido em ordem, que é o que os clientes pedem [09:14] Marcos, com a ressalva de que um evento em retry ou reprocessado da DLQ pode chegar depois de eventos posteriores do mesmo pedido (ver Consequências negativas e [ADR-003](ADR-003-retry-com-backoff-e-dlq.md)).

### Negativas

- **Bloqueio por cliente lento (head-of-line blocking).** Com um único worker processando em ordem de `created_at` [09:12] Diego e timeout de 10 s por chamada [09:42] Diego, se as chamadas de um lote forem feitas uma de cada vez, um cliente que segura a requisição atrasa todos os eventos que estão atrás dele, inclusive de outros clientes, em até 10 s por tentativa. Dois eventos de um cliente lento no mesmo lote já levam os demais além dos 10 s de "tempo real" [09:02] Marcos. É o mesmo efeito que motivou descartar o envio síncrono ("qualquer cliente lento vai travar" [09:04] Bruno), agora deslocado para dentro do worker. O backoff (primeiro retry só após 1 minuto [09:17] Diego) reduz a repetição, mas não elimina o problema quando um cliente tem muitos pedidos mudando de status ao mesmo tempo, cenário levantado em [09:38] Diego. A reunião não discutiu esse efeito; ele foi identificado na revisão deste ADR.
- O sistema passa a ter um segundo processo, com entry-point, script e `PrismaClient` próprios [09:11] Larissa [09:30] Bruno.
- Subir mais de um worker quebra a garantia de ordem por pedido [09:12] Diego. A operação precisa saber disso.
- Não há ordenação global, e isso é uma limitação conhecida [09:13] Larissa.
- **A ordem por pedido não se mantém durante retries.** Ela vem da leitura em ordem de `created_at` [09:12] Diego, mas um evento que falha volta só depois do backoff [09:17] Diego, e eventos posteriores do mesmo pedido podem passar na frente. Como tratar isso não foi decidido; está em aberto no [ADR-003](ADR-003-retry-com-backoff-e-dlq.md). A reunião não discutiu esse efeito; ele foi identificado na revisão deste ADR.
- Escalar horizontalmente não está resolvido. Diego citou partição por `order_id` ou lock pessimista como caminhos possíveis, mas disse que "isso é problema do futuro, não agora" [09:13] Diego. Nenhuma decisão foi tomada sobre isso.

### Trade-off

Troca-se escala horizontal e ordenação global por simplicidade operacional e ordem previsível por pedido. Aceitam-se até 2 segundos de latência de polling [09:10] Larissa e a restrição de um único worker [09:12] Diego, pois o requisito é abaixo de 10 segundos [09:02] Marcos e ninguém pediu ordenação global [09:14] Marcos.

### Fora desta decisão

Os itens a seguir não foram decididos aqui: múltiplos workers [09:13] Diego [09:13] Larissa, arquivamento de linhas entregues ("fora do escopo dessa feature" [09:08] Diego), rate limiting de saída ("observar e decidir depois" [09:39] Larissa), alertas por e-mail ("fora de escopo dessa fase" [09:37] Larissa) e dashboard visual ("não, agora não" [09:40] Larissa).

## Referências

- `docs/context/TRANSCRICAO.md` (reunião técnica; trechos [09:08] a [09:14], [09:28] e [09:30]).
- `src/server.ts` (existente): modelo de bootstrap e graceful shutdown (SIGINT e SIGTERM, linhas 20-21) para o novo `src/worker.ts` [09:11] Larissa.
- `src/config/database.ts` (existente): instância de `PrismaClient` do processo da API (linhas 4-10); o worker terá a sua [09:30] Bruno.
- `src/config/env.ts` (existente): `DATABASE_URL` (linha 7), reutilizada pelo worker [09:30] Bruno.
- `src/worker.ts` e `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts` (planejados, não existem) [09:11] Larissa [09:28] Bruno.
