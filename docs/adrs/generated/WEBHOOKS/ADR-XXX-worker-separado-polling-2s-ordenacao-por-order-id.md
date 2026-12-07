# ADR-XXX: Worker em processo separado com polling de 2s e ordenação por order_id (single-worker)

**Status:** Aceito
**Data:** Quinta-feira, reunião das 09:00 (a data de calendário não consta em `docs/context/TRANSCRICAO.md`); registro gerado em 07-12-2026
**ADRs Relacionados:** ADR-XXX (outbox transacional no MySQL), ADR-XXX (política de retry, backoff e dead letter). Ambos ainda são ADRs potenciais em `docs/adrs/potential-adrs/must-document/WEBHOOKS/` e não têm número atribuído.

> O módulo WEBHOOKS é PLANEJADO e não existe no código. Toda afirmação sobre a reunião cita `[hh:mm] Nome` de `docs/context/TRANSCRICAO.md`. Arquivos marcados como "(planejado)" ainda não existem.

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
- Processo separado da API, "não dentro da mesma instância da API" [09:11] Diego. Será uma entry-point nova, análoga a `src/server.ts`: um `src/worker.ts` e um script "npm run worker" [09:11] Larissa. Continua sendo o mesmo banco e a mesma stack [09:11] Diego.
- Localização da lógica: `src/worker.ts` como entry separada, com a lógica de processamento dentro do módulo, em `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts` [09:28] Bruno. A reunião não escolheu entre os dois nomes.
- Conexão com o banco: o worker usa um `PrismaClient` separado. "PrismaClient é por processo", com a mesma `DATABASE_URL` e instância nova por ser outro processo Node [09:30] Bruno.
- Ordenação: com um único worker, o processamento segue `created_at` da outbox, o que dá ordenação implícita por `order_id` [09:12] Diego. Foi "documentada como limitação conhecida": não há garantia de ordenação global, só por `order_id` e enquanto houver um único worker [09:13] Larissa.

Questões que a transcrição deixa em aberto:

- [PRECISA DE INPUT: tamanho do lote de leitura. Diego disse apenas "batch pequeno" [09:08] Diego, sem definir um valor.]
- [PRECISA DE INPUT: como o estado "processando" evita que um evento seja lido duas vezes, e como recuperar eventos "processando" órfãos após queda ou reinício do worker. O estado existe na outbox [09:08] Diego, mas o comportamento no shutdown e a recuperação não foram discutidos.]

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

- O requisito de menos de 10 segundos é atendido com folga: o pior caso de polling é 2 segundos [09:10] Larissa. O limite de 10 segundos para o cliente [09:02] Marcos não é afetado pelo intervalo de leitura.
- O ciclo de vida do worker fica independente da API, e o processo reaproveita o banco e a stack existentes [09:11] Diego.
- Cada cliente recebe os eventos de um mesmo pedido em ordem, que é o que os clientes pedem [09:14] Marcos.

### Negativas

- O sistema passa a ter um segundo processo, com entry-point, script e `PrismaClient` próprios [09:11] Larissa [09:30] Bruno.
- Subir mais de um worker quebra a garantia de ordem por pedido [09:12] Diego. A operação precisa saber disso.
- Não há ordenação global, e isso é uma limitação conhecida [09:13] Larissa.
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
