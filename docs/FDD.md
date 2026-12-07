# FDD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Autor** | Ricardo Gehrke Filho |
| **Status** | Pronto para implementação |
| **Data** | Semana da reunião técnica (a transcrição não informa a data) |
| **Base** | [RFC](RFC.md) · [ADRs](adrs/README.md) · [PRD](PRD.md) · `TRANSCRICAO.md` |

> **Convenção de rastreabilidade.** As decisões da reunião aparecem com `[hh:mm] Nome`. Os detalhes que a reunião deixou em aberto e que este documento fecha aparecem marcados com **[ESCOLHA]** (escolha de implementação). Arquivos que ainda não existem aparecem como *(novo)*.

---

## 1. Contexto e motivação técnica

Clientes B2B precisam saber em menos de 10s quando o status de um pedido muda ([09:00] Marcos, [09:02] Marcos). Hoje eles fazem polling em `GET /orders`.

No código, a mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`). O método roda dentro de um único `prisma.$transaction` que:

1. valida a transição com `canTransition` (`src/modules/orders/order.status.ts`);
2. debita ou repõe o estoque;
3. atualiza `orders`;
4. insere em `order_status_history`.

Não existe nenhum mecanismo de eventos, filas ou HTTP de saída na aplicação.

O RFC escolheu a arquitetura: outbox transacional + worker separado em polling + retry/DLQ + HMAC + at-least-once. Este documento especifica **como construir** essa arquitetura sobre o código atual.

## 2. Objetivos técnicos

| ID | Objetivo | Origem |
| --- | --- | --- |
| OBJ-01 | Gravar o evento na `webhook_outbox` **na mesma transação** de `changeStatus`. Se a gravação falhar, a mudança de status é desfeita | [09:40] Bruno, [09:41] Diego |
| OBJ-02 | Primeira tentativa de entrega em menos de 10s após o commit, com o cliente disponível | [09:02] Marcos, [09:10] Larissa |
| OBJ-03 | Um endpoint lento ou fora do ar não pode atrasar a entrega para outros endpoints | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| OBJ-04 | Todo evento termina em um de dois estados: `DELIVERED` ou DLQ. Nenhum fica pendurado | [09:15] Diego, [09:18] Diego |
| OBJ-05 | Toda entrega é assinada com HMAC-SHA256 usando a secret do endpoint e pode ser deduplicada pelo `X-Event-Id` | [09:22] Sofia, [09:25] Diego |
| OBJ-06 | Nenhuma dependência ou infraestrutura nova. Reuso de `AppError`, Pino, middlewares e padrão de módulos | [09:29] Bruno, [09:30] Larissa |

## 3. Escopo e exclusões

### 3.1 Incluso

- Módulo `src/modules/webhooks/` *(novo)*:
  - CRUD de endpoints;
  - rotação de secret;
  - histórico de entregas;
  - replay de DLQ.
- Função `publishWebhookEvent(tx, order, fromStatus, toStatus)` chamada por `changeStatus` ([09:41] Bruno).
- Worker `src/worker.ts` *(novo)* + `src/modules/webhooks/webhook.processor.ts` *(novo)* + script `npm run worker` ([09:11] Larissa, [09:28] Bruno).
- Quatro novas tabelas via migração Prisma: `webhook_endpoints`, `webhook_outbox`, `webhook_dead_letter`, `webhook_deliveries`.

### 3.2 Excluído

| Item | Motivo | Fonte |
| --- | --- | --- |
| Evento na **criação** do pedido (`OrderService.create`, `null → PENDING`) | Não discutido. A feature cobre só as transições feitas por `changeStatus` | Decisão do autor sobre [09:40] Bruno |
| Webhooks inbound | Só saída | [09:02] Marcos |
| E-mail ao cliente em caso de falhas | Próxima fase | [09:37] Larissa |
| Rate limiting de saída | Observar e decidir depois | [09:39] Larissa |
| Dashboard visual | Projeto do time de frontend | [09:40] Larissa |
| Arquivamento e retenção da outbox e das entregas | Fora desta feature | [09:08] Diego |
| Múltiplos workers / particionamento | Adiado | [09:13] Diego |
| Itens do pedido no payload | Payload enxuto | [09:43] Diego |
| Reprocessamento automático e replay em lote da DLQ | Só replay manual unitário | [09:18] Diego |
| Endpoint de listagem da DLQ | Não discutido. O admin obtém o id da DLQ pelo log `webhook_moved_to_dlq` (§8.1) | — |

## 4. Modelo de dados

Novos models em `prisma/schema.prisma`. Seguem a convenção existente: UUID `@db.Char(36)` ([09:51] Larissa), `@@map` em snake_case e `@@index` explícitos.

```prisma
enum WebhookOutboxStatus {
  PENDING      // "pendente"   ([09:08] Diego)
  PROCESSING   // "processando"
  DELIVERED    // "entregue"
  FAILED       // "falhou" — terminal; cópia vai para webhook_dead_letter
}

model WebhookEndpoint {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  secret                  String    @db.VarChar(128)
  previousSecret          String?   @db.VarChar(128)
  previousSecretExpiresAt DateTime?
  events                  Json      // array de OrderStatus assinados
  active                  Boolean   @default(true)
  deletedAt               DateTime?
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer Customer @relation(fields: [customerId], references: [id])
  outbox   WebhookOutbox[]

  @@index([customerId])
  @@map("webhook_endpoints")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36)
  eventId       String              @db.Char(36)
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)
  eventType     String              @db.VarChar(64)
  payload       Json
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime            @default(now())
  lastError     String?             @db.VarChar(1000)
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt

  webhook WebhookEndpoint @relation(fields: [webhookId], references: [id])

  @@index([status])                    // [09:08] Diego
  @@index([createdAt])                 // [09:08] Diego
  @@index([status, nextAttemptAt])     // [ESCOLHA] leitura de pendentes vencidos
  @@index([eventId])
  @@map("webhook_outbox")
}

model WebhookDeadLetter {
  id             String    @id @default(uuid()) @db.Char(36)
  outboxId       String    @unique @db.Char(36)
  webhookId      String    @db.Char(36)
  eventId        String    @db.Char(36)
  payload        Json
  failureReason  String    @db.VarChar(1000)   // [09:18] Diego
  failureCode    String    @db.VarChar(64)
  attempts       Int
  failedAt       DateTime  @default(now())     // [09:18] Diego
  replayedAt     DateTime?
  replayedById   String?   @db.Char(36)        // auditoria [09:36] Sofia

  @@index([webhookId])
  @@map("webhook_dead_letter")
}

model WebhookDelivery {
  id             String   @id @default(uuid()) @db.Char(36)
  outboxId       String   @db.Char(36)
  webhookId      String   @db.Char(36)
  eventId        String   @db.Char(36)
  attempt        Int
  success        Boolean
  responseStatus Int?
  responseBody   String?  @db.Text      // [ESCOLHA] truncado em 2 KB
  durationMs     Int
  errorCode      String?  @db.VarChar(64)
  createdAt      DateTime @default(now())

  @@index([webhookId, createdAt])
  @@map("webhook_deliveries")
}
```

Em `Customer`, entra o campo de relação `webhooks WebhookEndpoint[]`. É uma relação virtual do Prisma e não cria coluna em `customers`.

**[ESCOLHA] Escolhas de modelagem:**

- **Uma linha na outbox por par (evento, webhook)**, com o mesmo `eventId` em todas as linhas do mesmo evento ([ADR-007](adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md)).
- **`events` como `Json`.** O MySQL não tem array nativo. O filtro é feito em memória, porque um customer tem poucos endpoints.
- **Soft delete (`deletedAt`) no endpoint: proposta a validar com o time.** A reunião só definiu "DELETE pra remover" ([09:33] Bruno). A remoção lógica preserva o histórico de entregas e a evidência da DLQ, que a remoção física apagaria em cascata (RFC Q9).
- **Secret recuperável.** Ela é necessária para calcular o HMAC. A proteção em repouso fica para a revisão de segurança (RFC Q8, [09:46] Sofia).
- **Retenção.** `webhook_deliveries` cresce como a outbox. O endpoint expõe só as últimas 100 entregas ([09:34] Marcos), e a retenção fica fora do escopo.

## 5. Fluxos detalhados

### FDD-FLUXO-01: Criação do evento na outbox

Gatilho: `PATCH /api/v1/orders/:id/status` → `OrderController.changeStatus` → `OrderService.changeStatus`.

```
prisma.$transaction(async (tx) => {
  1. findUnique(order) / validações / canTransition        (existente)
  2. debitStock | replenishStock                          (existente)
  3. tx.order.update({ status: to })                      (existente)
  4. tx.orderStatusHistory.create(...)                    (existente)
  5. await publishWebhookEvent(tx, order, from, to)       ← NOVO
  6. findUnique(refreshed) e retorna                      (existente)
})
```

`publishWebhookEvent(tx, order, fromStatus, toStatus)` *(novo, em `src/modules/webhooks/webhook.publisher.ts`)*:

1. Busca os endpoints com `customerId = order.customerId`, `active = true` e `deletedAt = null`, usando o mesmo `tx`.
2. Filtra os endpoints cujo `events` contém `toStatus` ([09:33] Marcos). **Se nenhum sobrar, retorna sem inserir nada** ([09:34] Bruno).
3. Gera `eventId` (UUID v4, com a lib `uuid` que o projeto já usa).
4. Monta o payload **snapshot** ([09:52] Larissa) a partir de `order`, ainda com os dados do momento da transição (§6.3).
5. `tx.webhookOutbox.createMany`: uma linha por endpoint, com `status = PENDING`, `attempts = 0` e `nextAttemptAt = now()`.
6. Qualquer exceção sobe e o `$transaction` desfaz **tudo**, inclusive a mudança de status ([09:40] Bruno).

O resultado é que nenhum status muda sem evento registrado, e nenhum evento existe para uma mudança que foi desfeita ([09:06] Diego).

### FDD-FLUXO-02: Processamento pelo worker

`src/worker.ts` *(novo)*:
- cria o próprio `PrismaClient` via `createPrismaClient()` ([09:30] Bruno);
- inicia o loop;
- trata SIGINT/SIGTERM no mesmo padrão de `src/server.ts`.

A lógica de processamento fica em `src/modules/webhooks/webhook.processor.ts` *(novo)*.

```
startup:
  UPDATE webhook_outbox SET status=PENDING WHERE status=PROCESSING   -- recupera crash (origem de duplicatas, ADR-005)

loop:
  ciclo():
    1. lote = SELECT ... WHERE status=PENDING AND nextAttemptAt <= now()
              ORDER BY createdAt ASC LIMIT BATCH_SIZE
    2. UPDATE status=PROCESSING WHERE id IN (lote)
    3. grupos = agrupar(lote, por webhookId)            -- mantém createdAt ASC dentro do grupo
    4. executar grupos em paralelo, no máx. MAX_CONCURRENCY ao mesmo tempo:
         para cada evento do grupo, EM SEQUÊNCIA:
           entregar(evento)                              -- FDD-FLUXO-03
    5. aguardar 2s e repetir                             -- [09:09] Diego
```

**[ESCOLHA] Parâmetros** (constantes em `webhook.constants.ts` *(novo)*):

| Constante | Valor | Justificativa |
| --- | --- | --- |
| `POLL_INTERVAL_MS` | 2000 | [09:09] Diego |
| `BATCH_SIZE` | 50 | "batch pequeno" ([09:08] Diego) |
| `MAX_CONCURRENCY` | 10 | Teto de grupos (endpoints) processados ao mesmo tempo ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md)) |
| `HTTP_TIMEOUT_MS` | 10000 | [09:42] Diego |
| `MAX_PAYLOAD_BYTES` | 65536 | [09:24] Diego |
| `RETRY_DELAYS` | 1m, 5m, 30m, 2h, 12h | [09:17] Diego |

**[ESCOLHA] Detalhes do loop:**

- O próximo ciclo só é agendado com `setTimeout` depois que o anterior termina. Assim os ciclos nunca se sobrepõem.
- Agrupar por `webhookId` faz cada endpoint receber no máximo 1 requisição por vez, e um endpoint lento só atrasa os próprios eventos (OBJ-03).
- A paralelização usa apenas `Promise.allSettled` com um limitador simples escrito no módulo, sem biblioteca nova.

### FDD-FLUXO-03: Entrega de um evento

```
entregar(evento):
  endpoint = buscar(evento.webhookId)
  se endpoint inexistente, inativo ou deletado → moverParaDLQ(evento, WEBHOOK_INACTIVE)        -- sem retry
  corpo = JSON.stringify(evento.payload)
  se bytes(corpo) > 64KB → moverParaDLQ(evento, WEBHOOK_PAYLOAD_TOO_LARGE)                     -- [09:23] Sofia: "erra"
  headers = montarHeaders(evento, endpoint, corpo)                                              -- §6.2
  resposta = fetch(endpoint.url, { method: POST, body: corpo, headers,
                                   redirect: 'manual', signal: AbortSignal.timeout(10s) })
  registrar WebhookDelivery(attempt = evento.attempts + 1, status, corpo da resposta truncado, durationMs)
  2xx           → status=DELIVERED                                                              -- sucesso
  caso contrário → tratarFalha(evento, código)                                                  -- FDD-FLUXO-04
```

**[ESCOLHA] Detalhes da entrega:**

- O HTTP usa o `fetch` nativo do Node ≥ 20 (`package.json` → `engines`) e o HMAC usa `node:crypto`. Nenhuma dependência nova.
- **Redirects não são seguidos** (`redirect: 'manual'`): uma resposta 3xx conta como falha. Isso impede que um redirecionamento leve a entrega para uma URL `http` e contorne a exigência de HTTPS ([09:23] Sofia).
- **Classificação da resposta:**

| Resultado | Código interno | Tratamento |
| --- | --- | --- |
| 2xx | — | `DELIVERED` |
| 3xx, 4xx, 5xx | `WEBHOOK_DELIVERY_HTTP_ERROR` | retry |
| Sem resposta em 10s | `WEBHOOK_DELIVERY_TIMEOUT` | retry ([09:42] Diego) |
| DNS, conexão recusada ou TLS | `WEBHOOK_DELIVERY_NETWORK_ERROR` | retry |

### FDD-FLUXO-04: Retry com backoff

```
tratarFalha(evento, código):
  evento.attempts += 1                                   -- envios realizados
  se evento.attempts <= 5:                               -- 1 envio inicial + 5 retentativas (ADR-003)
     nextAttemptAt = now() + RETRY_DELAYS[evento.attempts - 1]
     status = PENDING, lastError = código
  senão:
     moverParaDLQ(evento, WEBHOOK_MAX_ATTEMPTS_EXCEEDED)
```

| Envio | Resultado | Próxima tentativa |
| --- | --- | --- |
| 1 (inicial) | falha | +1 min |
| 2 (retry 1) | falha | +5 min |
| 3 (retry 2) | falha | +30 min |
| 4 (retry 3) | falha | +2 h |
| 5 (retry 4) | falha | +12 h |
| 6 (retry 5) | falha | → DLQ (~14h36 após a primeira falha, [09:17] Diego) |

### FDD-FLUXO-05: DLQ

```
moverParaDLQ(evento, código):
  $transaction:
    UPDATE webhook_outbox SET status=FAILED, lastError=código WHERE id=evento.id
    INSERT webhook_dead_letter (outboxId, webhookId, eventId, payload, failureCode=código,
                                failureReason=<mensagem>, attempts, failedAt=now())   -- [09:18] Diego
  log warn webhook_moved_to_dlq
```

### FDD-FLUXO-06: Replay manual da DLQ

`POST /api/v1/admin/webhooks/dead-letter/:id/replay` ([09:18] Diego), protegido por `requireRole('ADMIN')` ([09:36] Larissa).

1. Busca a linha da DLQ. Se não existir: `WEBHOOK_DEAD_LETTER_NOT_FOUND`.
2. Se `replayedAt` já estiver preenchido: `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.
3. Se o endpoint estiver inativo ou deletado: `WEBHOOK_INACTIVE`.
4. Numa única transação:
   - a outbox volta a `status = PENDING`, com `attempts = 0`, `nextAttemptAt = now()` e `lastError = null`. O evento é recolocado na outbox como pendente ([09:18] Diego);
   - a linha da DLQ recebe `replayedAt = now()` e `replayedById = req.user.id`.
5. Log `webhook_dlq_replayed` com `userId`, `deadLetterId` e `eventId`. Isso cumpre a auditoria pedida ([09:36] Sofia).

**[ESCOLHA] Escolhas do replay:**

- **O contador zera:** o evento ganha um novo ciclo completo de 5 retentativas.
- **O `eventId` é mantido:** é o mesmo evento, e o cliente consegue deduplicar ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).
- **A linha da DLQ é marcada, não apagada:** isso preserva a evidência.

## 6. Contratos públicos

Prefixo `/api/v1` (`src/app.ts`). Todas as rotas exigem `Authorization: Bearer <JWT>` (`authenticate`). As respostas de erro seguem o formato do `errorMiddleware`: `{ "error": { "code", "message", "details"? } }`.

**Autorização:**
- O CRUD, a rotação e o histórico de entregas aceitam **qualquer role autenticada** ([09:37] Sofia).
- O replay exige **`ADMIN`** ([09:36] Sofia).
- O `customerId` vem no body ou na query, **nunca do JWT** ([09:32] Larissa).

### 6.1 Endpoints de gestão

#### FDD-CONTRATO-01: `POST /webhooks`. Cadastrar endpoint

([09:31] Marcos, [09:21] Bruno)

Request:
```http
POST /api/v1/webhooks
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{
  "customerId": "6f1c2a0e-8d1b-4a51-9f0e-2b7d3c9a1e44",
  "url": "https://api.atlascomercial.com.br/webhooks/oms",
  "events": ["SHIPPED", "DELIVERED"]
}
```

Validação (Zod, `webhook.schemas.ts` *(novo)*):

| Campo | Regra | Fonte |
| --- | --- | --- |
| `customerId` | `uuid` | — |
| `url` | URL válida, **`https:` obrigatório**, até 2048 caracteres | [09:23] Sofia |
| `events` | Array não vazio e sem repetição de `z.nativeEnum(OrderStatus)`, no mesmo padrão de `order.schemas.ts` | [09:33] Marcos |

Response `201 Created`. A secret é gerada pelo sistema e devolvida ([09:31] Marcos):
```json
{
  "id": "b3e7c9d2-1f4a-4c8e-9a6b-5d2e8f1a7c30",
  "customerId": "6f1c2a0e-8d1b-4a51-9f0e-2b7d3c9a1e44",
  "url": "https://api.atlascomercial.com.br/webhooks/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "createdAt": "2026-01-15T13:00:00.000Z",
  "updatedAt": "2026-01-15T13:00:00.000Z"
}
```

| Status | Quando |
| --- | --- |
| 201 | Criado |
| 400 | `VALIDATION_ERROR`, inclusive URL `http`: `details[].message` traz `WEBHOOK_INVALID_URL` |
| 401 | Token ausente ou inválido |
| 404 | `WEBHOOK_CUSTOMER_NOT_FOUND` |

**[ESCOLHA] Detalhes do cadastro:**

- A secret tem 32 bytes aleatórios (`crypto.randomBytes`), em hex.
- A secret aparece **somente** nesta resposta e na rotação (CONTRATO-05). Nunca é listada nem logada.

#### FDD-CONTRATO-02: `GET /webhooks?customerId=`. Listar endpoints do customer

([09:33] Bruno)

Request:
```http
GET /api/v1/webhooks?customerId=6f1c2a0e-8d1b-4a51-9f0e-2b7d3c9a1e44&page=1&pageSize=20
Authorization: Bearer eyJhbGciOi...
```

Response `200 OK`. É paginada com `paginated()` (`src/shared/http/response.ts`), sem a secret:
```json
{
  "data": [
    {
      "id": "b3e7c9d2-1f4a-4c8e-9a6b-5d2e8f1a7c30",
      "customerId": "6f1c2a0e-8d1b-4a51-9f0e-2b7d3c9a1e44",
      "url": "https://api.atlascomercial.com.br/webhooks/oms",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "secretRotationExpiresAt": null,
      "createdAt": "2026-01-15T13:00:00.000Z",
      "updatedAt": "2026-01-15T13:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

| Status | Quando |
| --- | --- |
| 200 | Ok (lista vazia se não houver nenhum endpoint) |
| 400 | `customerId` ausente ou inválido, ou `pageSize` > 100 |
| 401 | Não autenticado |

Endpoints com soft delete não aparecem.

#### FDD-CONTRATO-03: `PATCH /webhooks/:id`. Editar endpoint

([09:33] Bruno)

Request. Todos os campos são opcionais, mas pelo menos um precisa vir. `customerId` **não** é editável:
```http
PATCH /api/v1/webhooks/b3e7c9d2-1f4a-4c8e-9a6b-5d2e8f1a7c30
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{ "events": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```

Response `200 OK`: mesmo formato de item do CONTRATO-02.

| Status | Quando |
| --- | --- |
| 200 | Atualizado |
| 400 | `VALIDATION_ERROR` (body vazio, URL `http`, status inválido) |
| 401 | Não autenticado |
| 404 | `WEBHOOK_NOT_FOUND` (inexistente ou deletado) |

**[ESCOLHA] Semântica:** a mudança de `events` ou de `url` vale **apenas para eventos futuros**. Os eventos já enfileirados mantêm o filtro e o snapshot do momento da inserção ([ADR-007](adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md)). Para eventos pendentes, o worker usa a URL atual do endpoint.

#### FDD-CONTRATO-04: `DELETE /webhooks/:id`. Remover endpoint

([09:33] Bruno)

```http
DELETE /api/v1/webhooks/b3e7c9d2-1f4a-4c8e-9a6b-5d2e8f1a7c30
Authorization: Bearer eyJhbGciOi...
```

Response `204 No Content`, sem corpo.

| Status | Quando |
| --- | --- |
| 204 | Removido (soft delete, proposta a validar: RFC Q9) |
| 401 | Não autenticado |
| 404 | `WEBHOOK_NOT_FOUND` |

**[ESCOLHA] Semântica:** o endpoint deixa de receber eventos novos. Os eventos pendentes dele vão para a DLQ com `WEBHOOK_INACTIVE` quando o worker os pegar (FLUXO-03).

#### FDD-CONTRATO-05: `POST /webhooks/:id/rotate-secret`. Rotacionar secret

([09:21] Sofia. [ESCOLHA] O path é escolha de implementação.)

```http
POST /api/v1/webhooks/b3e7c9d2-1f4a-4c8e-9a6b-5d2e8f1a7c30/rotate-secret
Authorization: Bearer eyJhbGciOi...
```

Response `200 OK`:
```json
{
  "id": "b3e7c9d2-1f4a-4c8e-9a6b-5d2e8f1a7c30",
  "secret": "2c26b46b68ffc68ff99b453c1d30413413422d706483bfa0f98a5e886266e7ae",
  "previousSecretExpiresAt": "2026-01-16T15:30:00.000Z"
}
```

| Status | Quando |
| --- | --- |
| 200 | Secret nova gerada |
| 401 | Não autenticado |
| 404 | `WEBHOOK_NOT_FOUND` |

**Semântica:**
- A secret atual vira `previousSecret`, com `previousSecretExpiresAt = now() + 24h` ([09:21] Sofia).
- Durante esse período, as entregas levam **duas assinaturas** (§6.2), para o cliente continuar validando com a secret antiga até migrar.
- [ESCOLHA] Uma nova rotação dentro do período de 24h descarta a secret anterior, a mais antiga das duas.

#### FDD-CONTRATO-06: `GET /webhooks/:id/deliveries`. Histórico de entregas

([09:34] Marcos)

```http
GET /api/v1/webhooks/b3e7c9d2-1f4a-4c8e-9a6b-5d2e8f1a7c30/deliveries
Authorization: Bearer eyJhbGciOi...
```

Response `200 OK`. Traz as **últimas 100** tentativas, da mais recente para a mais antiga, com sucesso ou falha, payload, resposta e tempo de resposta ([09:34] Marcos):
```json
{
  "data": [
    {
      "id": "e1a9...",
      "eventId": "a4c1f6e2-7b3d-4e9a-8f2c-1d5b6e7a9c03",
      "attempt": 1,
      "success": false,
      "responseStatus": 503,
      "responseBody": "Service Unavailable",
      "durationMs": 184,
      "errorCode": "WEBHOOK_DELIVERY_HTTP_ERROR",
      "payload": { "event_id": "a4c1f6e2-7b3d-4e9a-8f2c-1d5b6e7a9c03", "event_type": "order.status_changed", "...": "..." },
      "createdAt": "2026-01-15T14:00:03.210Z"
    }
  ]
}
```

| Status | Quando |
| --- | --- |
| 200 | Ok |
| 401 | Não autenticado |
| 404 | `WEBHOOK_NOT_FOUND` |

O `payload` vem da linha correspondente da outbox (join por `outboxId`).

#### FDD-CONTRATO-07: `POST /admin/webhooks/dead-letter/:id/replay`. Replay de DLQ

([09:18] Diego, [09:36] Sofia)

```http
POST /api/v1/admin/webhooks/dead-letter/0d4f8a2b-6c1e-4b7a-9e3d-2f5a8c1b7e90/replay
Authorization: Bearer <JWT de usuário ADMIN>
```

Response `202 Accepted`. O reenvio é assíncrono e quem faz é o worker:
```json
{
  "deadLetterId": "0d4f8a2b-6c1e-4b7a-9e3d-2f5a8c1b7e90",
  "outboxId": "7c2e1b9a-3d4f-4a8e-b6c5-9e1d2f3a4b50",
  "eventId": "a4c1f6e2-7b3d-4e9a-8f2c-1d5b6e7a9c03",
  "status": "PENDING",
  "replayedAt": "2026-01-15T16:10:00.000Z",
  "replayedById": "1b2c3d4e-5f60-4a7b-8c9d-0e1f2a3b4c5d"
}
```

| Status | Quando |
| --- | --- |
| 202 | Evento recolocado na outbox |
| 401 | Não autenticado |
| 403 | `FORBIDDEN`: role diferente de `ADMIN` (`requireRole`) |
| 404 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` |
| 409 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` ou `WEBHOOK_INACTIVE` |

### 6.2 FDD-CONTRATO-08: Requisição de entrega ao cliente (outbound)

```http
POST https://api.atlascomercial.com.br/webhooks/oms
Content-Type: application/json
X-Event-Id: a4c1f6e2-7b3d-4e9a-8f2c-1d5b6e7a9c03
X-Webhook-Id: b3e7c9d2-1f4a-4c8e-9a6b-5d2e8f1a7c30
X-Timestamp: 2026-01-15T14:00:01.512Z
X-Signature: sha256=5d41402abc4b2a76b9719d911017c592ae2b6f1c3e8d4f7a9b0c1d2e3f4a5b6c

{"event_id":"a4c1f6e2-7b3d-4e9a-8f2c-1d5b6e7a9c03","event_type":"order.status_changed",...}
```

| Header | Conteúdo | Fonte |
| --- | --- | --- |
| `Content-Type` | `application/json` | [09:44] Diego |
| `X-Event-Id` | UUID do evento. É o mesmo em retries, replays e em todos os endpoints do mesmo evento | [09:25] Diego |
| `X-Webhook-Id` | id do endpoint cadastrado | [09:44] Sofia |
| `X-Timestamp` | Instante **do envio** (ISO 8601). Permite detectar replay attack | [09:44] Diego |
| `X-Signature` | `sha256=<hex>` = HMAC-SHA256(secret, corpo bruto). Durante a rotação, leva dois valores separados por vírgula: `sha256=<hex_nova>,sha256=<hex_antiga>` | [09:22] Sofia; o formato é [ESCOLHA] |

**Assinatura:**
- O HMAC é calculado **somente sobre o corpo bruto** enviado ([09:22] Sofia). [ESCOLHA] O `X-Timestamp` não entra na assinatura.
- O cliente deve recalcular o HMAC sobre os bytes recebidos e comparar em tempo constante.

**Resposta esperada do cliente:** qualquer 2xx dentro de 10s. O corpo da resposta é ignorado e só fica guardado, truncado, no histórico de entregas.

### 6.3 Payload do evento `order.status_changed`

([09:43] Diego)

```json
{
  "event_id": "a4c1f6e2-7b3d-4e9a-8f2c-1d5b6e7a9c03",
  "event_type": "order.status_changed",
  "timestamp": "2026-01-15T14:00:00.874Z",
  "order_id": "5e8b2c1d-9a7f-4e3b-8c6d-1f2a3b4c5d6e",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "6f1c2a0e-8d1b-4a51-9f0e-2b7d3c9a1e44",
  "total_cents": 125990
}
```

- `timestamp` é o instante da mudança de status, congelado no snapshot ([09:52] Larissa). Não confundir com o `X-Timestamp`, que é o instante do envio.
- Os campos vêm do model `Order` (`prisma/schema.prisma`): `id`, `orderNumber`, `customerId`, `totalCents`. O formato de `order_number` segue `reserveOrderNumber` (`ORD-000123`).
- **Itens do pedido não entram** ([09:43] Diego). Para obter detalhes, o cliente consulta `GET /orders/:id`.
- Limite: 64 KB serializado ([09:24] Diego).

## 7. Matriz de erros

As classes ficam em `src/shared/errors/webhook-errors.ts` *(novo)*, são exportadas por `src/shared/errors/index.ts` e estendem `AppError` ou suas subclasses. O `errorMiddleware` serializa todas sem nenhuma alteração ([09:29] Bruno).

### 7.1 Erros de API (respostas HTTP)

| Código | HTTP | Classe | Quando |
| --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | `WebhookNotFoundError extends AppError` | Endpoint inexistente ou com soft delete (CONTRATOS 03 a 06) |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | `WebhookCustomerNotFoundError extends AppError` | `customerId` inexistente no cadastro |
| `WEBHOOK_INVALID_URL` | 400 | Validação Zod → `ValidationError` | URL malformada ou sem `https` ([09:23] Sofia). Aparece em `details[].message` da resposta `VALIDATION_ERROR` |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `WebhookDeadLetterNotFoundError extends AppError` | Replay de id inexistente na DLQ |
| `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | `extends ConflictError` | Replay de item já reprocessado |
| `WEBHOOK_INACTIVE` | 409 | `extends ConflictError` | Replay para endpoint inativo ou deletado |

**Por que não reutilizar `NotFoundError`:** ele tem o código fixo `NOT_FOUND` e não aceita um código customizado (`src/shared/errors/http-errors.ts`). Por isso os 404 do módulo estendem `AppError` diretamente. `ConflictError` aceita `code`, então os 409 podem estendê-lo, como já faz `InvalidStatusTransitionError`.

Exemplo de resposta (formato do `errorMiddleware`):
```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

URL `http` recusada (formato do `validate` middleware):
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [{ "path": "url", "message": "WEBHOOK_INVALID_URL: url must use https" }]
  }
}
```

### 7.2 Códigos internos de falha de entrega

Esses códigos não viram resposta HTTP. Ficam em `webhook_deliveries.errorCode`, `webhook_outbox.lastError` e `webhook_dead_letter.failureCode`, e aparecem nos logs.

| Código | Retry? | Quando |
| --- | --- | --- |
| `WEBHOOK_DELIVERY_TIMEOUT` | Sim | Sem resposta em 10s ([09:42] Diego) |
| `WEBHOOK_DELIVERY_HTTP_ERROR` | Sim | Resposta 3xx, 4xx ou 5xx |
| `WEBHOOK_DELIVERY_NETWORK_ERROR` | Sim | Falha de DNS, conexão ou TLS |
| `WEBHOOK_MAX_ATTEMPTS_EXCEEDED` | → DLQ | 6º envio falhou ([09:15] Diego) |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | → DLQ direto | Corpo maior que 64 KB ([09:23] Sofia, [09:24] Larissa) |
| `WEBHOOK_INACTIVE` | → DLQ direto | O endpoint foi desativado ou removido com eventos pendentes |
| `WEBHOOK_SECRET_REQUIRED` | → DLQ direto | O endpoint está sem secret, um estado inválido que não deveria acontecer. Envio sem assinatura é proibido ([09:20] Sofia) |

[ESCOLHA] O payload acima de 64 KB é rejeitado **no worker**, não na inserção. Assim o limite nunca bloqueia uma mudança de status, e o evento continua registrado na DLQ como evidência.

## 8. Observabilidade

Por decisão do [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md), não entra nenhuma biblioteca de métricas ou tracing. A observabilidade usa logs estruturados do Pino (`src/shared/logger/index.ts`), consultas SQL sobre as tabelas do módulo e ids de correlação.

### 8.1 Logs

Logger Pino compartilhado:
- O worker usa o mesmo `logger`, com o campo extra `component: "webhook-worker"`.
- Os campos `*.secret` e `*.previousSecret` entram nos `redactPaths` ([09:22] Diego).

| Evento de log | Nível | Campos |
| --- | --- | --- |
| `webhook_event_enqueued` | info | `orderId`, `eventId`, `toStatus`, `webhookCount` |
| `webhook_worker_started` / `webhook_worker_stopped` | info | `pollIntervalMs`, `batchSize`, `maxConcurrency` / `signal` |
| `webhook_batch_claimed` | debug | `size`, `groups` |
| `webhook_delivery_succeeded` | info | `eventId`, `webhookId`, `outboxId`, `attempt`, `statusCode`, `durationMs`, `latencyMs` |
| `webhook_delivery_failed` | warn | os campos acima + `errorCode`, `nextAttemptAt` |
| `webhook_moved_to_dlq` | warn | `deadLetterId`, `eventId`, `webhookId`, `failureCode`, `attempts` |
| `webhook_dlq_replayed` | info | `deadLetterId`, `eventId`, `userId` (auditoria, [09:36] Sofia) |
| `webhook_secret_rotated` | info | `webhookId`, `userId`. **Nunca a secret** |
| `webhook_worker_stats` | info | `pendingDue`, `oldestPendingAgeMs`, `dlqUnreplayed`. [ESCOLHA] Emitido a cada 60s |

### 8.2 Métricas

Derivadas dos logs e de consultas SQL. Não há endpoint `/metrics`.

| Métrica | Fonte | Meta / alerta [ESCOLHA] |
| --- | --- | --- |
| **Latência da primeira entrega** (`latencyMs` = envio − `createdAt` da outbox, quando `attempt = 1`) | log `webhook_delivery_succeeded` | p95 < 10s ([09:02] Marcos) |
| **Backlog vencido** (`pendingDue`) e **idade do pendente mais antigo** | `webhook_worker_stats` | Idade > 10s de forma sustentada indica worker parado ou lento |
| **Taxa de sucesso por endpoint** | `webhook_deliveries` (`success`) | Queda brusca indica cliente com problema |
| **Itens na DLQ não reprocessados** | `webhook_dead_letter WHERE replayedAt IS NULL` | Qualquer aumento é investigado |
| **Distribuição de tentativas** | `webhook_deliveries.attempt` | — |

### 8.3 Tracing (correlação)

Não há tracing distribuído no projeto, e este documento não introduz um. A rastreabilidade de ponta a ponta usa ids de correlação:

- **`eventId`** é o identificador de trace do evento. Está na outbox, em cada entrega, na DLQ, em todos os logs do worker e no header `X-Event-Id` recebido pelo cliente. Com ele, o suporte e o cliente olham o mesmo evento.
- **`orderId`** liga o evento ao `order_status_history` e ao log `http_request` da API (`path: /api/v1/orders/:id/status`), que já carrega o `requestId` gerado pelo `requestLogger` (`src/middlewares/request-logger.middleware.ts`).
- **`outboxId`** distingue as entregas de um mesmo evento para endpoints diferentes.

## 9. Estratégias de resiliência

| Aspecto | Estratégia | Origem |
| --- | --- | --- |
| Timeout | 10s por requisição (`AbortSignal.timeout`) | [09:42] Diego |
| Retry | 5 retentativas, com espera de 1m, 5m, 30m, 2h e 12h | [09:17] Diego, [ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md) |
| Fallback | DLQ com replay manual por ADMIN. Não há fallback por e-mail nesta fase | [09:18] Diego, [09:37] Larissa |
| Isolamento entre clientes | Grupos por `webhookId` em paralelo (até 10), em sequência dentro do grupo | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| Crash do worker | Ao iniciar, as linhas em `PROCESSING` voltam para `PENDING`. Pode haver reenvio, coberto pelo at-least-once | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Worker fora do ar | Os eventos se acumulam como `PENDING` sem perda e são processados na volta, em ordem de `createdAt` | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Shutdown gracioso | SIGTERM interrompe novos ciclos, espera os envios em andamento (até 10s) e chama `prisma.$disconnect()` | Padrão de `src/server.ts` |
| Falha do banco no ciclo | O erro é logado e o próximo ciclo roda normalmente em 2s. O worker não encerra | [ESCOLHA] |

**Limitações aceitas** (RFC Q6 e Q7):
- A ordem por pedido vale só sem falhas: um evento em retentativa pode chegar depois do evento seguinte do mesmo pedido.
- O pior caso da primeira entrega é de cerca de 12s: até 2s de polling mais até 10s de timeout.

## 10. Integração com o sistema existente

| Arquivo | Tipo | Integração |
| --- | --- | --- |
| `src/modules/orders/order.service.ts` | **Alterado** | Em `changeStatus`, logo depois de `tx.orderStatusHistory.create(...)` e antes do `findUnique` final, entra `await publishWebhookEvent(tx, order, from, to)`. O `order` lido no início da transação já tem `id`, `orderNumber`, `customerId` e `totalCents`. Nenhuma assinatura pública muda e o `OrderService` não recebe dependência nova no construtor ([09:41] Diego). O método `create` **não** é alterado |
| `src/modules/orders/order.status.ts` | Reutilizado | A máquina de estados continua sendo a única autoridade sobre transições: só transições válidas chegam ao `publishWebhookEvent`. O enum `OrderStatus` define o vocabulário do campo `events` |
| `src/modules/orders/order.schemas.ts` | Referência | Padrão `z.nativeEnum(OrderStatus)` e `z.string().uuid()`, replicado em `webhook.schemas.ts` |
| `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` | Reutilizado | Base das classes `Webhook*Error` (§7). `ConflictError` aceita código customizado; `NotFoundError` não, e por isso há subclasses próprias de `AppError` |
| `src/shared/errors/index.ts` | **Alterado** | Exporta as classes de `webhook-errors.ts` *(novo)* |
| `src/middlewares/error.middleware.ts` | Sem alteração | Já serializa `AppError`, `ZodError` e Prisma `P2002`/`P2025` ([09:29] Bruno) |
| `src/middlewares/auth.middleware.ts` | Reutilizado | `authenticate` em todas as rotas do módulo. `requireRole('ADMIN')` no replay, no mesmo padrão de `src/modules/users/user.routes.ts`. `req.user.id` alimenta `replayedById` e os logs de auditoria |
| `src/middlewares/validate.middleware.ts` | Reutilizado | `validate({ body, params, query })` com os schemas do módulo |
| `src/middlewares/request-logger.middleware.ts` | Reutilizado | `requestId` e o log `http_request` correlacionam a chamada `PATCH /orders/:id/status` com o evento (§8.3) |
| `src/shared/logger/index.ts` | **Alterado** | `redactPaths` ganha `*.secret` e `*.previousSecret`. O worker usa o mesmo `logger` |
| `src/shared/http/response.ts` | Reutilizado | `paginated()` na listagem (CONTRATO-02) |
| `src/routes/index.ts` | **Alterado** | Tipo `Controllers` ganha `webhooks`. Rotas `router.use('/webhooks', buildWebhookRouter(...))` e `router.use('/admin/webhooks', buildWebhookAdminRouter(...))` |
| `src/app.ts` | **Alterado** | `buildControllers` instancia `WebhookRepository` → `WebhookService` → `WebhookController`, no padrão dos demais módulos |
| `src/server.ts` | Referência | Modelo de bootstrap e shutdown para `src/worker.ts` *(novo)* |
| `src/config/database.ts` | Reutilizado | O worker chama `createPrismaClient()` para ter uma instância própria ([09:30] Bruno) |
| `src/config/env.ts` | Reutilizado | O worker valida o mesmo env (`DATABASE_URL`, `LOG_LEVEL`). Não há variável obrigatória nova |
| `prisma/schema.prisma` | **Alterado** | Quatro models e um enum novos (§4) e a relação `Customer.webhooks`. Migração nova em `prisma/migrations/` |
| `package.json` | **Alterado** | Scripts `"worker": "node --env-file=.env dist/worker.js"` e `"worker:dev": "tsx watch --env-file=.env src/worker.ts"`. `tsconfig.build.json` já inclui `src/**/*.ts`, então o worker entra no build sem mudança |
| `tests/setup.ts` | **Alterado** | `beforeEach` passa a limpar `webhookDelivery`, `webhookDeadLetter`, `webhookOutbox` e `webhookEndpoint` **antes** de `order` e `customer`, por causa das FKs |
| `tests/helpers/factories.ts` | **Alterado** | Nova factory `createTestWebhook(customerId, overrides)` |

Estrutura do módulo *(novo)*, no padrão de `src/modules/orders/`:
```
src/modules/webhooks/
├── webhook.controller.ts
├── webhook.service.ts
├── webhook.repository.ts
├── webhook.routes.ts          (buildWebhookRouter, buildWebhookAdminRouter)
├── webhook.schemas.ts
├── webhook.publisher.ts       (publishWebhookEvent)
├── webhook.processor.ts       (ciclo do worker, entrega, retry, DLQ)
├── webhook.signature.ts       (HMAC-SHA256, geração de secret)
└── webhook.constants.ts
src/worker.ts
```

## 11. Dependências e compatibilidade

- **Runtime:** Node ≥ 20, como já exige o `package.json`. Usa `fetch`, `AbortSignal.timeout` e `node:crypto`, todos nativos. A lib `uuid` já existe no projeto. **Nenhuma dependência nova** ([09:29] Bruno).
- **Banco:** a migração só adiciona tabelas. Nenhuma coluna existente muda.
- **API existente:** o contrato de `PATCH /orders/:id/status` não muda. A latência dele cresce só pelos SELECTs e INSERTs do publisher.
- **Ordem de deploy:**
  1. `prisma migrate deploy`;
  2. deploy da API;
  3. subir o worker (`npm run worker`).

  Se o worker subir depois da API, os eventos ficam acumulados e não se perdem.
- **Rollback:** desligar o worker interrompe as entregas sem afetar os pedidos. Remover a chamada em `changeStatus` desativa a feature.
- **Clientes:** precisam de endpoint HTTPS, validação HMAC e deduplicação por `X-Event-Id`. O PM documenta isso no portal ([09:26] Marcos).
- **Processo:** antes do deploy, a Sofia revisa o código de segurança (HMAC e geração de secret) por pelo menos 2 dias úteis ([09:46] Sofia).

## 12. Critérios de aceite técnicos

| ID | Critério | Como verificar |
| --- | --- | --- |
| CA-01 | Uma transição válida para um status assinado cria uma linha `PENDING` por endpoint elegível, todas com o mesmo `eventId` | Teste de integração em `tests/` com `PATCH /orders/:id/status` |
| CA-02 | Uma transição para um status que ninguém assina não cria nenhuma linha | Integração |
| CA-03 | Se `publishWebhookEvent` falha, o status, o histórico e o estoque ficam como estavam | Integração com falha simulada |
| CA-04 | Criar um pedido (`POST /orders`) não gera evento | Integração |
| CA-05 | O worker entrega em até 10s após o commit para um endpoint que responde 2xx | Teste com servidor HTTP local |
| CA-06 | Um endpoint que nunca responde não atrasa em mais de 2 ciclos a entrega para outro endpoint do mesmo lote | Teste com dois servidores locais, um deles travado |
| CA-07 | Falhas seguidas produzem 6 envios com as esperas 1m/5m/30m/2h/12h, e depois a linha fica `FAILED` com cópia na DLQ | Unitário do processador com relógio controlado |
| CA-08 | `X-Signature` confere com HMAC-SHA256(secret, corpo), e durante a rotação traz as duas assinaturas por até 24h | Unitário de `webhook.signature.ts` |
| CA-09 | URL `http` → 400 `VALIDATION_ERROR` com `WEBHOOK_INVALID_URL` | Integração |
| CA-10 | A secret só aparece nas respostas de criação e rotação, nunca na listagem nem nos logs | Integração + inspeção de log |
| CA-11 | Replay com role `OPERATOR` → 403. Com `ADMIN` → 202, outbox volta para `PENDING` com `attempts = 0` e o mesmo `eventId`, `replayedById` preenchido e log `webhook_dlq_replayed` | Integração |
| CA-12 | `GET /webhooks/:id/deliveries` retorna no máximo 100 itens, do mais recente para o mais antigo | Integração |
| CA-13 | Payload maior que 64 KB vai direto para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`, sem tentar enviar | Unitário |
| CA-14 | Linhas `PROCESSING` deixadas por um crash voltam para `PENDING` quando o worker reinicia | Unitário/integração |
| CA-15 | Os testes existentes (`tests/orders.test.ts`, `tests/auth.test.ts`) continuam passando | `npm test` |

## 13. Riscos e mitigação

| Risco | Prob. | Impacto | Mitigação |
| --- | --- | --- | --- |
| Um endpoint lento ou travado atrasa os outros clientes | Média | Alto | Paralelismo por `webhookId` com teto de 10 (FLUXO-02), coberto pelo CA-06 |
| Entregas duplicadas, por crash ou por timeout com o cliente tendo processado | Média | Médio | `X-Event-Id` estável e recuperação de `PROCESSING` documentada. O cliente deduplica ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) |
| Evento em retentativa chega depois do evento seguinte do mesmo pedido | Média | Baixo | O payload traz `from_status`, `to_status` e `timestamp` para o cliente reconciliar (RFC Q6) |
| Secret vaza por log | Baixa | Alto | `redactPaths`, secret nunca devolvida fora da criação e da rotação, CA-10, revisão da Sofia |
| Secret em texto no banco | Média | Alto | Acesso restrito ao banco. A forma de proteção em repouso é decidida na revisão de segurança (RFC Q8) |
| Outbox e entregas crescem sem limite | Alta | Baixo | Índices em `status`/`nextAttemptAt`/`createdAt`. Retenção em entrega futura ([09:08] Diego) |
| Worker parado sem ninguém perceber | Baixa | Alto | Log `webhook_worker_stats` com `oldestPendingAgeMs`, com alerta quando passar de 10s de forma sustentada |
| Publisher deixa a transação de `changeStatus` mais lenta | Baixa | Médio | Uma consulta por `customerId` (indexada) e um `createMany`. Nenhuma chamada HTTP dentro da transação |
| SSRF: URL cadastrada aponta para a rede interna | Média | Alto | Só HTTPS e redirects não seguidos. O bloqueio de IPs privados não foi discutido e entra como item da revisão de segurança ([09:46] Sofia) |
