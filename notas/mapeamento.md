# Mapeamento inicial — código + transcrição

> Notas de trabalho (insumo para ADRs, RFC, FDD, PRD e Tracker). Toda linha tem origem:
> `[hh:mm] Nome` para a transcrição ou `caminho:linha` para o código.
> Itens marcados com [ATENCAO] são ambiguidades/lacunas — **não inventar**, decidir conscientemente ou registrar como questão em aberto.

---

## Parte A — Mapeamento do código

### A1. Stack e estrutura geral

| Item | Onde | Observação |
| --- | --- | --- |
| Node >= 20, ESM (`"type": "module"`), TypeScript, Express 4, Prisma 5 (MySQL), Zod, Pino, JWT, uuid, Vitest | `package.json` | Não há lib de fila, Redis, métricas (Prometheus) nem tracing (OpenTelemetry) |
| Scripts: `dev` e `start` apontam só para `src/server.ts` | `package.json:11-13` | Não existe script `worker` → será criado (`npm run worker`) |
| Entry point da API: `bootstrap()`, `app.listen`, graceful shutdown em SIGINT/SIGTERM com `prisma.$disconnect()` | `src/server.ts` | Modelo para o futuro `src/worker.ts` |
| Composição manual de dependências (repo → service → controller) | `src/app.ts:26-53` (`buildControllers`) | O módulo webhooks entra aqui |
| `express.json({ limit: '1mb' })` | `src/app.ts:59` | Limite de **entrada**; não tem relação com os 64KB de **saída** |
| Rotas montadas em `/api/v1` | `src/app.ts:67`, `src/routes/index.ts:21-31` | Webhooks: `router.use('/webhooks', ...)` e `/admin/webhooks/...` |
| Validação de env com Zod (`NODE_ENV`, `PORT`, `LOG_LEVEL`, `DATABASE_URL`, `JWT_SECRET`, `JWT_EXPIRES_IN`) | `src/config/env.ts` | Worker reutiliza o mesmo `env` (mesma `DATABASE_URL`) |
| `createPrismaClient()` + singleton `prisma` | `src/config/database.ts` | Worker cria instância própria por processo ([09:30] Bruno) |

### A2. Padrão de módulos

Cada domínio em `src/modules/<dominio>/` com `*.controller.ts`, `*.service.ts`, `*.repository.ts`, `*.routes.ts`, `*.schemas.ts`
(ex.: `src/modules/orders/`, `src/modules/customers/`, `src/modules/products/`, `src/modules/users/`; `auth` não tem repository).

- **Routes**: função `buildXRouter(controller)`, `router.use(authenticate)`, `validate({ params, body, query })` — `src/modules/orders/order.routes.ts`, `src/modules/customers/customer.routes.ts`
- **Controller**: handlers como arrow `RequestHandler` com `try/catch → next(err)`; `req.user` checado → `UnauthorizedError` — `src/modules/orders/order.controller.ts`
- **Service**: recebe repository + `PrismaClient`; transações via `this.prisma.$transaction(async (tx) => ...)`; `type TxClient = Prisma.TransactionClient` — `src/modules/orders/order.service.ts:24`
- **Repository**: classe sobre `PrismaClient` — `src/modules/orders/order.repository.ts`
- **Schemas**: Zod, `idParamSchema = z.object({ id: z.string().uuid() })`, paginação `page`/`pageSize` (máx. 100), tipos via `z.infer` — `src/modules/orders/order.schemas.ts`
- **Resposta paginada**: `paginated()` → `{ data, pagination: { page, pageSize, total, totalPages } }` — `src/shared/http/response.ts`

### A3. Máquina de estados do pedido

`src/modules/orders/order.status.ts`

```
PENDING → PAID | CANCELLED
PAID → PROCESSING | CANCELLED
PROCESSING → SHIPPED | CANCELLED
SHIPPED → DELIVERED
DELIVERED, CANCELLED → (terminais)
```

- `canTransition`, `allowedTransitions`, `isTerminal`, `shouldDebitStock` (PENDING→PAID), `shouldReplenishStock` (PAID/PROCESSING→CANCELLED)
- Enum `OrderStatus` em `prisma/schema.prisma:16-23` → base do **filtro de eventos** do webhook (lista de status assinados)

### A4. Transação do `changeStatus` (ponto crítico de integração)

`src/modules/orders/order.service.ts:126-179`

Dentro de um único `this.prisma.$transaction(async (tx) => { ... })`:
1. `tx.order.findUnique` (com items) → `NotFoundError('Order')`
2. `from === to` → `ConflictError(..., 'INVALID_STATUS_TRANSITION')`
3. `!canTransition` → `InvalidStatusTransitionError`
4. debita/repõe estoque (`debitStock` / `replenishStock`)
5. `tx.order.update({ status: to })`
6. `tx.orderStatusHistory.create({ fromStatus, toStatus, changedById, reason })`
7. recarrega o pedido e retorna

[NOTA] **Ponto de inserção**: entre o passo 6 e o 7, `await publishWebhookEvent(tx, order, from, to)` ([09:41] Bruno). Falha na inserção → exceção → rollback de tudo ([09:40] Bruno).

[ATENCAO] `create()` (`order.service.ts:50-124`) também grava histórico (`null → PENDING`), mas **a reunião só fala de `changeStatus`**. Não incluir evento na criação sem decisão — registrar como fora de escopo ou questão em aberto.

### A5. Erros

| Item | Onde |
| --- | --- |
| `AppError(message, statusCode, errorCode, details?)` | `src/shared/errors/app-error.ts` |
| `BadRequestError` 400, `ValidationError` 400 `VALIDATION_ERROR`, `UnauthorizedError` 401, `ForbiddenError` 403, `NotFoundError` 404 `NOT_FOUND`, `ConflictError` 409, `UnprocessableEntityError` 422 | `src/shared/errors/http-errors.ts` |
| Erros de domínio especializando as classes base com código próprio: `InvalidStatusTransitionError` (`INVALID_STATUS_TRANSITION`), `InsufficientStockError` (`INSUFFICIENT_STOCK`) | `src/shared/errors/http-errors.ts:45-63` |
| Barrel de exports | `src/shared/errors/index.ts` |
| Códigos ad hoc via parâmetro `code`: `INACTIVE_PRODUCT`, `INVALID_ORDER_STATE_FOR_DELETE` | `src/modules/orders/order.service.ts:70,187` |

[NOTA] Padrão para `WEBHOOK_*`: subclasses de `NotFoundError`/`ConflictError`/`UnprocessableEntityError`/`BadRequestError` ou uso do parâmetro `code`.
[ATENCAO] `NotFoundError` tem código fixo `NOT_FOUND` (não aceita `code`) → `WEBHOOK_NOT_FOUND` exige subclasse de `AppError` com 404 ou estender o construtor. Decidir no FDD sem alterar o código existente (só criar classes novas no módulo).

### A6. Middlewares

| Middleware | Onde | Uso no webhook |
| --- | --- | --- |
| `authenticate` (JWT Bearer → `req.user = { id, email, role }`) | `src/middlewares/auth.middleware.ts:27-47` | Todas as rotas de webhook |
| `requireRole(...roles)` → `ForbiddenError('Insufficient permissions')` | `src/middlewares/auth.middleware.ts:49-61` | Replay da DLQ com `requireRole('ADMIN')` ([09:36] Larissa) |
| Exemplo real de uso de `requireRole('ADMIN')` | `src/modules/users/user.routes.ts:15` | Modelo a copiar |
| Roles existentes: `ADMIN`, `OPERATOR` | `prisma/schema.prisma:11-14` | CRUD = qualquer role autenticada ([09:37] Sofia) |
| `validate({ body, query, params })` → `ValidationError` com `details[{path,message}]` | `src/middlewares/validate.middleware.ts` | Schemas Zod do webhook (https, 64KB etc.) |
| `errorMiddleware`: trata `AppError`, `ZodError`, Prisma `P2002`→409, `P2025`→404; resto → 500 + `logger.error` | `src/middlewares/error.middleware.ts` | Nada muda ([09:29] Bruno). Formato: `{ error: { code, message, details? } }` |
| `requestLogger`: gera/propaga `X-Request-Id`, loga `http_request` com `durationMs`, `userId` | `src/middlewares/request-logger.middleware.ts` | Base para correlação/tracing (único "tracing" existente) |

### A7. Logger

`src/shared/logger/index.ts` — Pino, `base: { service: 'order-management-api', env }`, timestamp ISO, `redact` em `authorization`, `cookie`, `*.password`, `*.passwordHash`, `*.token`, `*.accessToken`.

[ATENCAO] `secret` **não** está nos redact paths. O FDD deve exigir que o módulo nunca logue a secret (ou incluir o path na configuração do logger do worker). Isso vem do código + preocupação da reunião ([09:22] Diego sobre secret vazada em log), não é requisito literal.

### A8. Modelo de dados (Prisma)

`prisma/schema.prisma`
- Todos os IDs: `String @id @default(uuid()) @db.Char(36)` → outbox também usa UUID ([09:51] Larissa)
- `Order`: `id`, `orderNumber`, `customerId`, `status`, `subtotalCents`, `discountCents`, `totalCents`, `notes`, `createdById`, timestamps → origem dos campos do payload (`order_number`, `total_cents`, `customer_id`)
- `OrderStatusHistory`: `fromStatus?`, `toStatus`, `changedAt`, `changedById`, `reason`
- `Customer` → FK de `webhook_endpoints.customer_id`
- Convenção: models PascalCase + `@@map("snake_case")`, `@@index` explícitos
- Migração inicial: `prisma/migrations/20260519182739_init/migration.sql`

Novas tabelas (da reunião): `webhook_endpoints` (config), `webhook_outbox`, `webhook_dead_letter`, + histórico de entregas (`webhook_deliveries`, [ATENCAO] nome não definido na reunião, só o endpoint `GET /webhooks/:id/deliveries`).

### A9. Testes

- `tests/setup.ts` limpa as tabelas em `beforeEach` (ordem de FK) → as novas tabelas precisarão entrar nessa limpeza
- `tests/orders.test.ts`, `tests/auth.test.ts`, `tests/helpers/factories.ts` (supertest + Vitest, banco real)

### A10. Outras observações

- `docs-old/adrs/README.md` sugere nomes `0001-titulo.md`, mas o enunciado exige `ADR-NNN-titulo-em-kebab-case.md` → seguir o enunciado
- Não existe nada de eventos/fila/notificação no código (vácuo proposital)

---

## Parte B — Análise da transcrição

Participantes: **Larissa** (Tech Lead), **Marcos** (PM), **Bruno** (Eng. Pleno, Pedidos), **Diego** (Eng. Sênior, Plataforma; entra às 09:05), **Sofia** (Segurança).

### B1. Contexto e problema

| # | Item | Fonte |
| --- | --- | --- |
| C1 | 3 clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) pediram notificação em tempo real de mudança de status | [09:00] Marcos |
| C2 | Hoje fazem polling em `GET /orders` → integração lenta e cara | [09:00] Marcos |
| C3 | Risco de churn: Atlas pode migrar para concorrente se não sair até fim do trimestre | [09:00] Marcos |
| C4 | "Tempo real" = abaixo de 10 segundos | [09:02] Marcos |
| C5 | Somente outbound (nós → cliente) | [09:02] Marcos, [09:03] Sofia |
| C6 | Prazo pedido pela Atlas: fim de novembro | [09:45] Marcos |

### B2. Decisões fechadas (→ ADRs)

| # | Decisão | Fonte principal | Alternativas descartadas |
| --- | --- | --- | --- |
| D1 | **Padrão Outbox no MySQL**: inserir em `webhook_outbox` na mesma transação de `orders` + `order_status_history` | [09:06] Diego, [09:08] Larissa (decide) | Síncrono no service ([09:04] Bruno, [09:06] Diego); Redis Streams/fila ([09:07] Larissa, [09:07] Diego: overengineering para time pequeno) |
| D2 | **Worker em processo separado, polling a cada 2s** | [09:09] Diego, [09:10] Larissa (decide), [09:11] Diego | Trigger de banco / LISTEN-NOTIFY ([09:09] Bruno → [09:09] Diego: MySQL não notifica processo externo); worker dentro da API ([09:11] Diego: reinício da API mata o worker) |
| D3 | **Retry: 5 tentativas, backoff 1m/5m/30m/2h/12h (~15h), depois DLQ em tabela separada `webhook_dead_letter`** | [09:15]–[09:17] Diego, [09:17] Larissa (decide), [09:18] Diego | Retry indefinido ([09:15] Diego: evento pendurado para sempre); 3 tentativas ([09:16] Bruno → [09:16] Diego: pouco, manutenção de 2h); marcar `failed` na própria outbox ([09:17] Larissa pergunta → [09:18] Diego: tabela separada é mais limpa) |
| D4 | **HMAC-SHA256 sobre o corpo, secret por endpoint, rotação com grace period de 24h** | [09:20]–[09:22] Sofia (decide [09:22]) | Secret global ([09:21] Sofia: se vaza uma, vaza tudo) |
| D5 | **At-least-once com `X-Event-Id` (UUID) para dedup no cliente** | [09:24]–[09:25] Diego, [09:26] Larissa (decide) | Exactly-once ([09:25] Diego: exige coordenação dos dois lados) |
| D6 | **Reuso dos padrões do projeto**: módulo `src/modules/webhooks`, AppError, `WEBHOOK_*`, Pino, error middleware, Zod, requireRole | [09:27]–[09:30] Bruno, [09:30] Larissa (decide) | Introduzir ferramentas novas ([09:29] Bruno: "não vamos botar nada novo") |

Decisões secundárias (candidatas a ADR extra ou só FDD):

| # | Decisão | Fonte |
| --- | --- | --- |
| D7 | Payload em **snapshot** renderizado na inserção da outbox (não renderizar no envio) | [09:52] Larissa, [09:52] Diego, [09:52] Bruno |
| D8 | IDs UUID na outbox (padrão do projeto) | [09:51] Larissa |
| D9 | Filtro de eventos aplicado **na inserção** da outbox; se nenhum webhook do customer quer o status, não insere | [09:34] Bruno, [09:34] Diego |
| D10 | `publishWebhookEvent(tx, order, fromStatus, toStatus)`: função que recebe o `tx` (sem injetar repository no OrderService) | [09:41] Bruno, [09:41] Diego |
| D11 | Ordering: só por `order_id` e só enquanto houver single-worker (limitação conhecida) | [09:12] Diego, [09:13] Larissa, [09:14] Marcos |
| D12 | Timeout HTTP de 10s → falha → retry | [09:42] Diego |
| D13 | Limite de payload 64KB → erro (não truncar) | [09:23] Sofia, [09:24] Diego, [09:24] Larissa (RNF, não ADR) |
| D14 | URL obrigatoriamente `https`; `http` → erro de validação no schema Zod | [09:23] Sofia (RNF, não ADR) |
| D15 | PrismaClient separado no worker (mesma `DATABASE_URL`) | [09:30] Bruno, [09:11] Diego |
| D16 | customer_id vem do body/path, **não do JWT** (JWT é do operador) | [09:32] Bruno, [09:32] Marcos, [09:32] Larissa |

### B3. Requisitos funcionais

| # | Requisito | Fonte |
| --- | --- | --- |
| RF1 | Cadastrar webhook (POST): `url`, lista de status, customer_id; **secret gerada pelo sistema e devolvida na criação** | [09:31] Marcos, [09:32] Larissa |
| RF2 | Editar webhook (PATCH) | [09:33] Bruno |
| RF3 | Remover webhook (DELETE) | [09:33] Bruno |
| RF4 | Listar webhooks de um customer (GET) | [09:33] Bruno |
| RF5 | Filtro de eventos por endpoint (lista de status, ex.: só SHIPPED e DELIVERED) | [09:33] Marcos, [09:33] Bruno |
| RF6 | Config armazena url + secret + customer_id + estado ativo | [09:21] Bruno, [09:21] Sofia |
| RF7 | Rotacionar secret via API; antiga válida por 24h em paralelo | [09:21] Sofia |
| RF8 | Histórico de entregas: `GET /webhooks/:id/deliveries` (últimos 100, sucesso/falha, payload, response, tempo de resposta) | [09:34] Marcos |
| RF9 | Replay manual da DLQ: `POST /admin/webhooks/dead-letter/:id/replay` → recoloca na outbox como pendente | [09:18] Diego, [09:35] Diego |
| RF10 | Replay exige role ADMIN (reusa `requireRole`) e **loga quem fez** (auditoria) | [09:36] Sofia, [09:36] Larissa |
| RF11 | CRUD de configuração: qualquer role autenticada (por enquanto) | [09:36] Marcos, [09:37] Sofia |
| RF12 | Evento gerado na mudança de status do pedido (`changeStatus`), na mesma transação | [09:06] Diego, [09:40] Bruno |
| RF13 | Envio assinado com headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`, `Content-Type: application/json` | [09:44] Diego, [09:44] Sofia, [09:45] Diego |
| RF14 | Payload JSON: `event_id`, `event_type` (`order.status_changed`), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, campos básicos (ex.: `total_cents`); **sem items** | [09:43] Diego, [09:44] Bruno |
| RF15 | Mover para DLQ após esgotar tentativas, com payload, motivo da falha e timestamp | [09:18] Diego |

### B4. Requisitos não funcionais / restrições

| # | Item | Fonte |
| --- | --- | --- |
| RNF1 | Latência < 10s (polling 2s; mínimo 2s no pior caso aceito) | [09:02] Marcos, [09:10] Larissa |
| RNF2 | Atomicidade: status não pode mudar sem evento; falha na outbox → rollback | [09:40] Bruno, [09:41] Diego |
| RNF3 | Mudança de status não pode depender da disponibilidade do cliente | [09:04] Bruno |
| RNF4 | TLS obrigatório (https) | [09:23] Sofia |
| RNF5 | Payload ≤ 64KB, senão erro | [09:23] Sofia, [09:24] Diego, [09:24] Larissa |
| RNF6 | Timeout HTTP 10s | [09:42] Diego |
| RNF7 | Índices em `status` e `created_at` na outbox; leitura de pendentes em batch pequeno | [09:08] Diego |
| RNF8 | Status da outbox: pendente, processando, falhou, entregue | [09:08] Diego |
| RNF9 | Worker = processo separado, mesmo banco e mesma stack | [09:11] Diego, [09:11] Bruno |
| RNF10 | Ordering por order_id apenas com single-worker | [09:12] Diego, [09:13] Larissa |
| RNF11 | Revisão de segurança da Sofia: ≥ 2 dias úteis antes do deploy (HMAC e geração de secret) | [09:46] Sofia, [09:49] Sofia |
| RNF12 | Estimativa: 3 sprints (outbox+DLQ 1; worker+retry 1; CRUD+deliveries ½; integração+E2E ½; HMAC/schemas extra) | [09:46] Larissa, [09:47] Larissa |
| RNF13 | Cliente deve estar preparado para receber duplicados (documentar no portal do dev) | [09:24] Diego, [09:26] Marcos |

### B5. Fora de escopo — descartado/adiado ([ATENCAO] nunca virar requisito)

| # | Item | Status | Fonte |
| --- | --- | --- | --- |
| X1 | Envio síncrono no service de orders | Descartado | [09:04] Bruno, [09:06] Diego |
| X2 | Redis Streams / Redis Cluster / fila externa | Descartado | [09:07] Larissa, [09:07] Diego |
| X3 | Trigger de banco / notificação reativa | Descartado | [09:09] Diego |
| X4 | Webhooks inbound (cliente → nós) | Fora de escopo | [09:02] Marcos |
| X5 | Exactly-once | Descartado | [09:25] Diego |
| X6 | Notificação por e-mail quando webhook falha | **Adiado** (próxima fase) | [09:37] Larissa, [09:38] Marcos |
| X7 | Rate limiting de envio | **Em aberto** ("observar e decidir depois") | [09:38] Diego, [09:39] Larissa |
| X8 | Dashboard visual para o cliente | Fora de escopo (projeto do time de frontend) | [09:40] Larissa |
| X9 | Arquivamento de entregues após ~30 dias | Fora de escopo desta feature | [09:08] Diego |
| X10 | Múltiplos workers / particionamento por order_id / lock pessimista | Adiado ("problema do futuro") | [09:13] Diego |
| X11 | Ordering global | Não garantido | [09:13] Larissa, [09:14] Marcos |
| X12 | customer_id vindo do JWT | Descartado | [09:32] Larissa |
| X13 | Endurecer permissões do CRUD por role | Adiado ("mais pra frente") | [09:37] Sofia |
| X14 | Truncar payload grande | Descartado (erra) | [09:23] Sofia |
| X15 | Items do pedido no payload | Descartado (cliente consulta `GET /orders/:id`) | [09:43] Diego |
| X16 | Retry indefinido / 3 tentativas | Descartado | [09:15]–[09:16] Diego |

### B6. Questões em aberto (→ RFC)

| # | Questão | Fonte |
| --- | --- | --- |
| Q1 | Rate limiting de saída por cliente | [09:38] Diego, [09:39] Larissa |
| Q2 | Escalar para múltiplos workers mantendo ordering (particionar por order_id vs lock pessimista) | [09:13] Bruno, [09:13] Diego |
| Q3 | E-mail de alerta ao cliente com falhas seguidas (depois de medir impacto) | [09:37] Larissa |
| Q4 | Política de arquivamento/retenção da outbox (~30 dias) | [09:08] Diego |
| Q5 | Endurecimento de permissões do CRUD | [09:37] Sofia |

### B7. Ambiguidades e lacunas [ATENCAO] (decidir sem inventar)

1. **"5 tentativas" vs 5 intervalos**: a progressão 1m/5m/30m/2h/12h tem 5 esperas, e a "última tentativa" vem ~15h após a primeira falha ([09:17] Diego). Isso sugere 1 envio inicial + 5 retries. Escolher uma interpretação e aplicar a mesma em todos os docs.
2. **Uma linha de outbox por evento ou por (evento × webhook)?** Um customer pode ter vários endpoints (`X-Webhook-Id` existe por isso, [09:44] Sofia). Afeta a semântica do `X-Event-Id` ("único por evento", [09:25] Diego). Não foi decidido.
3. **Armazenamento da secret**: precisa ser recuperável para assinar (HMAC), então não pode ser hash. Criptografia em repouso não foi discutida, então não afirmar.
4. **O que a assinatura cobre**: "HMAC-SHA256 sobre o corpo do request" ([09:22] Sofia). O `X-Timestamp` existe para detectar replay ([09:44] Diego), mas não foi dito que entra na assinatura.
5. **Formato do `X-Signature`** (hex? prefixo `sha256=`?): não definido. É detalhe de FDD, então marcar como escolha de implementação.
6. **Nome/estrutura da tabela de deliveries**: só o endpoint foi definido ([09:34] Marcos).
7. **Endpoint de rotação**: o requisito existe ([09:21] Sofia), mas o path não. Propor no FDD (ex.: `POST /webhooks/:id/rotate-secret`) deixando claro que é proposta.
8. **Classificação de resposta do cliente** (quais status HTTP contam como sucesso ou retry): não discutido; só timeout = falha ([09:42] Diego).
9. **Métricas e tracing**: o FDD exige, mas a reunião não definiu e o código só tem Pino + `X-Request-Id`. Basear em logs estruturados e no `requestLogger` existente, sem prometer stack nova (respeitando D6).
10. **Evento na criação do pedido** (`create()` → PENDING): não discutido.
11. **Arquivo do processador**: "`webhook.worker.ts` ou `webhook.processor.ts`" ([09:28] Bruno). Escolher um.
12. **Métricas de sucesso do PRD**: só há metas quantitativas em latência < 10s ([09:02] Marcos), prazo de 3 sprints / fim de novembro e reter os 3 clientes ([09:00] Marcos). Não inventar outras.

---

## Parte C — Pontos de integração (para a seção obrigatória do FDD)

| Arquivo real | Integração |
| --- | --- |
| `src/modules/orders/order.service.ts` | `changeStatus` chama `publishWebhookEvent(tx, order, from, to)` dentro do `$transaction` |
| `src/modules/orders/order.status.ts` | Os status do enum/máquina de estados formam o vocabulário do filtro de eventos |
| `src/shared/errors/http-errors.ts` / `src/shared/errors/app-error.ts` / `src/shared/errors/index.ts` | Novas classes `Webhook*Error` estendendo as existentes, códigos `WEBHOOK_*` |
| `src/middlewares/auth.middleware.ts` | `authenticate` no CRUD, `requireRole('ADMIN')` no replay (modelo em `src/modules/users/user.routes.ts`) |
| `src/middlewares/error.middleware.ts` | Sem alteração: já serializa `AppError`/Zod/Prisma |
| `src/middlewares/validate.middleware.ts` | Schemas Zod do módulo (https, filtro de status, UUID) |
| `src/shared/logger/index.ts` | Logger Pino reutilizado na API e no worker (atenção à secret, ver A7) |
| `src/routes/index.ts` + `src/app.ts` | Registrar `buildWebhookRouter` e montar as dependências em `buildControllers` |
| `src/server.ts` | Modelo de bootstrap e shutdown para o novo `src/worker.ts` |
| `src/config/database.ts` / `src/config/env.ts` | Worker usa `createPrismaClient()` próprio e o mesmo `env` |
| `prisma/schema.prisma` | Novos models com UUID `Char(36)`, `@@map`, `@@index([status])`, `@@index([createdAt])` |
| `package.json` | Novo script `worker` |
| `tests/setup.ts` | Limpeza das novas tabelas |

---

## Parte D — Decisões de interpretação (tomadas pelo autor, não pela reunião)

| # | Ambiguidade (B7) | Decisão adotada | Base |
| --- | --- | --- | --- |
| I1 | "5 tentativas" | 1 envio inicial + 5 retentativas (6 envios); esperas 1m/5m/30m/2h/12h ≈ 14h36 | [09:15] Diego, [09:17] Diego |
| I2 | Granularidade da outbox | 1 linha por (evento × webhook); mesmo `event_id` em todas as linhas do mesmo evento | [09:34] Bruno, [09:25] Diego, [09:44] Sofia, [09:52] Larissa |
| I3 | Evento na criação do pedido | Fora de escopo; só transições via `changeStatus` (**confirmado pelo autor**) | [09:40] Bruno, [09:48] Larissa |
| I4 | Escopo da assinatura | HMAC só sobre o corpo; `X-Timestamp` não assinado | [09:22] Sofia, [09:44] Diego |
| I5 | Formato do `X-Signature` | `sha256=<hex>` (escolha de implementação) | — |
| I6 | Classificação da resposta | 2xx = sucesso; não-2xx, timeout e erro de rede = falha que entra em retry | [09:42] Diego |
| I7 | Observabilidade | Logs estruturados Pino + correlação por ids; sem nova stack | [09:29] Bruno |
| I8 | Nome do processador | `src/modules/webhooks/webhook.processor.ts` + entry point `src/worker.ts` | [09:28] Bruno |
| I9 | Armazenamento da secret | Recuperável (necessário para o HMAC); proteção em repouso fica para a revisão de segurança | [09:46] Sofia |
