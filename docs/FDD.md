# FDD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Autor** | Ricardo Gehrke Filho |
| **Status** | Rascunho para implementação (depende da revisão do [RFC](RFC.md)) |
| **Data** | 2026-12-07 |
| **Documentos relacionados** | [PRD](PRD.md) · [RFC](RFC.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md) |

## Como ler este documento

Cada afirmação tem uma de três origens, e o texto deixa claro qual é:

| Origem | Como aparece | Exemplo |
| --- | --- | --- |
| **Decidido na reunião** | Citação `[hh:mm] Nome` da [transcrição](../TRANSCRICAO.md) | Polling de 2s `[09:10] Larissa` |
| **Padrão do código existente** | Caminho do arquivo | Formato de erro de `src/middlewares/error.middleware.ts` |
| **Não decidido** | Marcador **`PENDENTE (Q-xx)`** apontando para a questão em aberto do [RFC](RFC.md#5-questões-em-aberto) ou da [seção 13](#13-pendências-específicas-deste-fdd) | Ordem durante o retry, **PENDENTE (Q-07)** |

Valores numéricos que a reunião não fixou viram **parâmetros de configuração** validados em `src/config/env.ts`, sem valor escolhido aqui. Nenhuma decisão nova é tomada neste documento.

Arquivos que **ainda não existem** e serão criados pela feature aparecem sempre com a marca **(novo)**. Todo caminho sem essa marca existe hoje no repositório.

---

## 1. Contexto e motivação técnica

Três clientes B2B fazem polling em `GET /orders` para descobrir mudanças de status e querem ser notificados em menos de 10 segundos `[09:00] Marcos`, `[09:02] Marcos`. O OMS não tem nenhum mecanismo de evento ou notificação externa.

Toda mudança de status passa por `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), que abre uma transação Prisma (`this.prisma.$transaction`) e, dentro dela:

1. busca o pedido com os itens;
2. valida a transição com `canTransition` (`src/modules/orders/order.status.ts`);
3. debita ou repõe estoque (`shouldDebitStock` / `shouldReplenishStock`);
4. atualiza `orders.status` e grava `order_status_history`.

O evento de webhook precisa nascer **dentro dessa transação**, para que não exista mudança de status sem evento nem evento sem mudança `[09:40] Bruno`, `[09:41] Diego`. O envio HTTP não pode acontecer nessa transação, que já é pesada `[09:04] Bruno`. As decisões que levam a este desenho estão nos [ADRs 001 a 007](adrs/README.md).

## 2. Objetivos técnicos

| ID | Objetivo | Origem |
| --- | --- | --- |
| OBJ-01 | Gravar o evento de forma atômica com a mudança de status | `[09:40] Bruno`, [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| OBJ-02 | Entregar ao cliente em menos de 10s após a mudança, em condições normais | `[09:02] Marcos`, `[09:10] Larissa` |
| OBJ-03 | Não bloquear nem atrasar a API por causa de clientes lentos ou fora do ar | `[09:04] Bruno`, `[09:11] Diego` |
| OBJ-04 | Retentar falhas por cerca de 15h e preservar o que esgotar as tentativas | `[09:17] Larissa`, `[09:18] Diego` |
| OBJ-05 | Permitir ao cliente verificar origem e integridade de cada requisição | `[09:19] Sofia`, `[09:22] Sofia` |
| OBJ-06 | Permitir ao cliente deduplicar eventos | `[09:25] Diego` |
| OBJ-07 | Não introduzir infraestrutura nova e seguir os padrões do projeto | `[09:07] Diego`, `[09:30] Larissa` |

## 3. Escopo e exclusões

**Incluso nesta fase**

- Módulo `src/modules/webhooks/` **(novo)** com CRUD de configuração, rotação de secret, histórico de entregas e replay de DLQ `[09:27] Bruno`, `[09:31] Marcos`, `[09:33] Bruno`, `[09:34] Marcos`, `[09:35] Diego`.
- Publicação do evento `order.status_changed` a partir de `changeStatus` `[09:41] Bruno`, `[09:43] Diego`.
- Worker em processo separado (`src/worker.ts` **(novo)**, script `npm run worker` **(novo)**) `[09:11] Larissa`.
- Tabelas novas via migration Prisma.

**Fora de escopo** (não implementar)

| Item | Origem |
| --- | --- |
| Webhooks de entrada (clientes enviando para a plataforma) | `[09:02] Marcos` |
| Aviso por email quando o webhook falha | `[09:37] Larissa` |
| Rate limiting de saída por cliente (observar antes de decidir) | `[09:39] Larissa` |
| Painel visual para o cliente | `[09:40] Larissa` |
| Múltiplos workers em paralelo | `[09:13] Diego` |
| Arquivamento de eventos entregues | `[09:08] Diego` |
| Garantia de ordem global e exactly-once | `[09:13] Larissa`, `[09:25] Diego` |
| Enviar os itens do pedido no payload | `[09:43] Diego` |

## 4. Modelo de dados

As tabelas seguem as convenções de `prisma/schema.prisma`: `id String @id @default(uuid()) @db.Char(36)` `[09:51] Larissa`, campos em camelCase com `@@map` para nomes de tabela em snake_case, `createdAt`/`updatedAt` e índices explícitos.

### 4.1 `webhook_endpoints` (configuração)

Conteúdo definido em `[09:21] Bruno` / `[09:21] Sofia`: url, secret, customer e estado ativo, mais a lista de status de interesse `[09:33] Marcos`. O nome da tabela não foi definido na reunião (Q-11) e segue o padrão plural do schema.

| Campo | Tipo | Notas |
| --- | --- | --- |
| `id` | `Char(36)` | Enviado ao cliente em `X-Webhook-Id` `[09:44] Sofia` |
| `customerId` | `Char(36)`, FK `Customer` | Informado no body, não vem do JWT `[09:32] Larissa` |
| `url` | `VarChar(2048)` | Somente `https` `[09:23] Sofia` |
| `events` | `Json` (array de `OrderStatus`) | Status que o endpoint quer receber `[09:33] Marcos` |
| `secret` | `VarChar` | Gerada pela plataforma `[09:31] Marcos`. Forma de armazenamento: **PENDENTE (Q-10)** |
| `previousSecret` | `VarChar?` | Secret anterior durante a rotação `[09:21] Sofia` |
| `previousSecretExpiresAt` | `DateTime?` | Fim da janela de 24h `[09:21] Sofia` |
| `active` | `Boolean`, default `true` | `[09:21] Bruno` |
| `createdAt` / `updatedAt` | `DateTime` | Padrão do schema |

Índice: `@@index([customerId, active])`, usado na publicação (seção 5.1).

### 4.2 `webhook_outbox`

Nome definido em `[09:06] Diego`. Estados e índices em `[09:08] Diego`. Uma linha por par (evento, endpoint), porque cada endpoint tem sua própria secret e seu próprio `X-Webhook-Id` `[09:21] Sofia`, `[09:44] Sofia`.

| Campo | Tipo | Notas |
| --- | --- | --- |
| `id` | `Char(36)` | Identificador da linha |
| `eventId` | `Char(36)` | UUID gerado na entrada na outbox, enviado em `X-Event-Id` `[09:25] Diego`. Igual para todos os endpoints do mesmo evento. Separado de `id` para permitir as duas respostas de Q-09 |
| `webhookEndpointId` | `Char(36)`, FK | |
| `orderId` | `Char(36)` | Sem FK: o evento é um snapshot e não deve sumir se o pedido for removido `[09:52] Larissa` |
| `eventType` | `VarChar(64)` | `order.status_changed` `[09:43] Diego` |
| `payload` | `Json` | Renderizado na inserção (snapshot) `[09:52] Larissa`, `[09:52] Bruno` |
| `status` | enum `PENDING`, `PROCESSING`, `FAILED`, `DELIVERED` | `[09:08] Diego` |
| `attempts` | `Int`, default `0` | Chamadas HTTP já feitas |
| `nextAttemptAt` | `DateTime` | Quando o worker pode pegar a linha. Igual a `createdAt` na inserção |
| `lastError` | `VarChar(500)?` | Código `WEBHOOK_*` da última falha (seção 7.2) |
| `correlationId` | `VarChar(64)?` | `X-Request-Id` da requisição de origem (seção 9.3) |
| `createdAt` / `updatedAt` | `DateTime` | |

Índices: `@@index([status, createdAt])` `[09:08] Diego`, `@@index([status, nextAttemptAt])` para o retry e `@@unique([eventId, webhookEndpointId])`.

Semântica dos estados: `PENDING` aguarda o primeiro envio ou o próximo retry; `PROCESSING` está em envio pelo worker; `DELIVERED` foi entregue; `FAILED` esgotou as tentativas e foi copiado para a DLQ.

### 4.3 `webhook_dead_letter`

Nome e conteúdo em `[09:18] Diego`: payload, motivo da falha e timestamp.

| Campo | Tipo | Notas |
| --- | --- | --- |
| `id` | `Char(36)` | Usado no endpoint de replay |
| `outboxId` | `Char(36)` | Linha de origem |
| `eventId`, `webhookEndpointId`, `orderId`, `eventType` | | Copiados da outbox |
| `payload` | `Json` | `[09:18] Diego` |
| `failureReason` | `VarChar(500)` | Último código `WEBHOOK_*` e resumo `[09:18] Diego` |
| `attempts` | `Int` | |
| `failedAt` | `DateTime` | `[09:18] Diego` |
| `replayedAt` / `replayedById` | `DateTime?` / `Char(36)?` | Registro do replay, para auditoria `[09:36] Sofia` e para impedir replay duplicado |

### 4.4 `webhook_deliveries` (histórico)

Necessária para atender `GET /webhooks/:id/deliveries`, com sucesso ou falha, payload, resposta e tempo de resposta `[09:34] Marcos`. A reunião não definiu onde persistir esses dados nem o nome da tabela (Q-11). Este desenho é a consequência mínima do requisito.

| Campo | Tipo | Notas |
| --- | --- | --- |
| `id` | `Char(36)` | |
| `webhookEndpointId` | `Char(36)`, FK | |
| `outboxId`, `eventId` | `Char(36)` | |
| `attempt` | `Int` | 1 = envio inicial |
| `success` | `Boolean` | `[09:34] Marcos` |
| `requestPayload` | `Json` | `[09:34] Marcos` |
| `responseStatus` | `Int?` | Nulo em timeout ou erro de rede |
| `responseBody` | `Text?` | Trecho truncado; limite em `WEBHOOK_DELIVERY_RESPONSE_MAX_BYTES` |
| `durationMs` | `Int` | `[09:34] Marcos` |
| `errorCode` | `VarChar(64)?` | Código `WEBHOOK_*` |
| `createdAt` | `DateTime` | |

Índice: `@@index([webhookEndpointId, createdAt])`.

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox (dentro de `changeStatus`)

```mermaid
sequenceDiagram
    participant C as OrderController
    participant S as OrderService.changeStatus
    participant P as publishWebhookEvent
    participant DB as MySQL (transação)
    C->>S: changeStatus(id, input, userId)
    S->>DB: findUnique(order + items)
    S->>S: canTransition / estoque
    S->>DB: update orders, create order_status_history
    S->>P: publishWebhookEvent(tx, order, from, to)
    P->>DB: busca webhook_endpoints ativos do customer
    alt nenhum endpoint quer "to"
        P-->>S: retorna sem gravar
    else há endpoints interessados
        P->>P: monta o payload (snapshot) e valida o limite de 64KB
        P->>DB: createMany webhook_outbox (PENDING)
    end
    S->>DB: COMMIT (ou ROLLBACK de tudo se algo falhar)
```

1. Depois de `tx.orderStatusHistory.create(...)`, `changeStatus` chama `publishWebhookEvent(tx, order, from, to)`. A função recebe o client da transação e não injeta repositório no `OrderService` `[09:41] Bruno`, `[09:41] Diego`.
2. A função busca em `webhook_endpoints` os registros com `customerId = order.customerId` e `active = true` cujo `events` contém `to`. Se não houver nenhum, retorna sem gravar `[09:34] Bruno`.
3. Monta o payload uma única vez (formato na seção 6.8), com um `eventId` novo (UUID v4, biblioteca `uuid` já declarada em `package.json`) e `timestamp` do momento da mudança `[09:43] Diego`, `[09:52] Larissa`.
4. Se o payload serializado passar de `WEBHOOK_MAX_PAYLOAD_BYTES` (64KB), lança `WebhookPayloadTooLargeError` `[09:23] Sofia`, `[09:24] Larissa`. Por estar dentro da transação, isso desfaz a mudança de status, o que respeita a regra "não pode ter caso de status mudar e evento não sair" `[09:40] Bruno`. Pelo formato enxuto, Diego avalia que nenhum evento chega perto do limite `[09:24] Diego`.
5. Grava uma linha `PENDING` por endpoint interessado, com `attempts = 0` e `nextAttemptAt = now()`.
6. Qualquer erro em 2 a 5 propaga, e o Prisma faz rollback da transação inteira `[09:40] Bruno`.

O evento só é emitido em `changeStatus`. A criação do pedido (status inicial `PENDING`, em `OrderService.create`) não passa por esse método. **PENDENTE (P-04)**.

### 5.2 Processamento pelo worker

```mermaid
flowchart TD
    T[tick a cada WEBHOOK_POLL_INTERVAL_MS = 2s] --> Q["SELECT PENDING com nextAttemptAt <= now<br/>ORDER BY createdAt LIMIT WEBHOOK_BATCH_SIZE"]
    Q --> M[marca o lote como PROCESSING]
    M --> E[para cada linha: carrega o endpoint e assina]
    E --> H["POST url (timeout 10s)"]
    H -->|2xx| OK[DELIVERED + linha em webhook_deliveries]
    H -->|timeout / não 2xx / erro de rede| F{attempts <= 5?}
    F -->|sim| R[PENDING, nextAttemptAt = now + backoff]
    F -->|não| D[FAILED + insert webhook_dead_letter]
```

1. **Bootstrap** (`src/worker.ts` **(novo)**): cria o logger e o `PrismaClient` do processo (`src/config/database.ts`), na mesma `DATABASE_URL` `[09:30] Bruno`, e trata `SIGINT`/`SIGTERM` como `src/server.ts` (seção 8.4).
2. **Tick** a cada `WEBHOOK_POLL_INTERVAL_MS` (2000) `[09:09] Diego`. Um tick só começa depois que o anterior termina.
3. **Leitura do lote:** linhas `PENDING` com `nextAttemptAt <= now()`, ordenadas por `createdAt`, até `WEBHOOK_BATCH_SIZE` linhas. A reunião só disse "batch pequeno" `[09:08] Diego`, então o valor fica **PENDENTE (P-01)**.
4. **Reserva:** as linhas lidas passam a `PROCESSING` numa transação curta. Com uma única instância `[09:12] Diego`, não há disputa entre workers.
5. **Envio:** para cada linha, carrega o endpoint, monta os headers (seção 6.8), assina (seção 5.5) e faz `POST` com timeout de `WEBHOOK_HTTP_TIMEOUT_MS` (10000) `[09:42] Diego`.
6. **Resultado:** uma resposta 2xx marca a linha como `DELIVERED`. Qualquer outro resultado segue o fluxo 5.3. Toda tentativa grava uma linha em `webhook_deliveries`.
7. **Paralelismo dentro do lote:** se as chamadas saem uma de cada vez ou várias ao mesmo tempo é **PENDENTE (Q-06)**. O worker expõe o parâmetro `WEBHOOK_CONCURRENCY`, em que `1` significa uma de cada vez. Com valor maior que 1, eventos de um mesmo `orderId` continuam saindo um depois do outro, para preservar a ordem por pedido `[09:13] Larissa`.
8. **Linhas `PROCESSING` órfãs** (worker caiu no meio do envio): a forma de recuperação não foi discutida, **PENDENTE (P-02)**. Como existe uma única instância, a opção mais simples, devolver para `PENDING` no startup, não gera disputa; mesmo assim, precisa ser confirmada.

### 5.3 Retry com backoff

Decidido em `[09:17] Larissa`. A interpretação da contagem está em [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md), **PENDENTE de confirmação (Q-08)**:

| Chamada | `attempts` após falhar | Espera até a próxima | Tempo desde a 1ª falha |
| --- | --- | --- | --- |
| Envio inicial | 1 | 1 min | 0 |
| Retry 1 | 2 | 5 min | 1 min |
| Retry 2 | 3 | 30 min | 6 min |
| Retry 3 | 4 | 2 h | 36 min |
| Retry 4 | 5 | 12 h | 2h36 |
| Retry 5 | 6 | vai para a DLQ | 14h36 |

A sequência fica numa constante do módulo (`WEBHOOK_RETRY_SCHEDULE_MS = [60_000, 300_000, 1_800_000, 7_200_000, 43_200_000]`), não em configuração, porque é uma decisão fechada. Após uma falha: `attempts += 1`, `lastError = <código>`. Se ainda houver item na sequência, a linha volta a `PENDING` com `nextAttemptAt = now + WEBHOOK_RETRY_SCHEDULE_MS[attempts - 1]`; senão, vai para o fluxo 5.4.

Contam como falha `[09:42] Diego`:
- timeout de 10s (`WEBHOOK_DELIVERY_TIMEOUT`);
- resposta não 2xx (`WEBHOOK_DELIVERY_HTTP_ERROR`);
- erro de rede, DNS ou TLS (`WEBHOOK_DELIVERY_NETWORK_ERROR`).

**Ordem por pedido durante o retry:** enquanto um evento espera o backoff, eventos posteriores do mesmo pedido podem ser entregues antes dele. Reter esses eventos ou deixá-los seguir é **PENDENTE (Q-07)**. Se a decisão for reter, a consulta do passo 5.2.3 precisa excluir os `orderId` que têm linha `PENDING` com `attempts > 0` e `createdAt` anterior.

### 5.4 DLQ e replay

Mover para a DLQ é uma transação única: `webhook_outbox.status = FAILED` mais o insert em `webhook_dead_letter` com `failureReason = WEBHOOK_MAX_ATTEMPTS_EXCEEDED: <último erro>` `[09:15] Diego`, `[09:18] Diego`.

Replay via `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (seção 6.7), somente ADMIN `[09:36] Larissa`:

1. Busca a linha da DLQ. Se não existir, retorna `WEBHOOK_DEAD_LETTER_NOT_FOUND`. Se `replayedAt` já estiver preenchido, retorna `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.
2. Numa transação: grava uma nova linha em `webhook_outbox` com o mesmo `payload`, `status = PENDING`, `attempts = 0` e `nextAttemptAt = now()`, e preenche `replayedAt`/`replayedById` na DLQ `[09:18] Diego`.
3. Grava o log de auditoria `webhook_dead_letter_replayed` com o ADMIN, o `requestId` e os IDs envolvidos `[09:36] Sofia`.

Manter o `eventId` original ou gerar um novo é **PENDENTE (Q-09)**. Com o original, o cliente que já tinha recebido o evento deduplica. A coluna `eventId` separada (4.2) suporta as duas opções.

### 5.5 Assinatura e rotação de secret

- **Assinatura:** HMAC-SHA256 do corpo exato enviado, com a secret do endpoint, no header `X-Signature` `[09:20] Sofia`, `[09:22] Sofia`. Usa o módulo `crypto` nativo do Node (>= 20, conforme `package.json`). A codificação do valor (hex ou base64, com ou sem prefixo de algoritmo) é **PENDENTE (P-03)**, para a revisão de segurança `[09:46] Sofia`.
- **Geração da secret:** feita pela plataforma, devolvida só na criação e na rotação `[09:31] Marcos`. O algoritmo e o tamanho ficam para a revisão de Sofia `[09:46] Sofia` (**Q-10**).
- **Rotação** (`POST /api/v1/webhooks/:id/secret/rotate`, seção 6.5) `[09:21] Sofia`: gera uma secret nova, move a atual para `previousSecret` e define `previousSecretExpiresAt = now + 24h`. Depois desse prazo, a antiga deixa de valer `[09:21] Sofia`.
- **Assinatura durante as 24h de convivência:** a reunião não definiu como as duas secrets convivem no envio, por exemplo duas assinaturas no header ou continuar com a antiga até o fim do prazo. **PENDENTE (Q-10)**.
- **Nova rotação dentro da janela de 24h:** o que acontece com a secret que já era "antiga" não foi discutido. **PENDENTE (P-05)**.

## 6. Contratos públicos

**Convenções**, todas de padrões existentes:
- **Prefixo das rotas:** `/api/v1`, de `src/app.ts`.
- **Autenticação:** `Authorization: Bearer <jwt>` (`authenticate` em `src/middlewares/auth.middleware.ts`).
- **Formato de erro:** `{ "error": { "code", "message", "details?" } }` (`src/middlewares/error.middleware.ts`).
- **Paginação:** `{ "data": [...], "pagination": { page, pageSize, total, totalPages } }` (`src/shared/http/response.ts`).
- **Nomes de campos:** camelCase, como no resto da API.
- **Validação:** schemas Zod com o middleware `validate` (`src/middlewares/validate.middleware.ts`).
- **Permissões:** o CRUD aceita qualquer role autenticada `[09:37] Sofia`; o replay exige `ADMIN` `[09:36] Larissa`.

O payload enviado ao cliente (6.8) usa snake_case, conforme os nomes ditos em `[09:43] Diego`, porque é um contrato à parte, publicado no portal `[09:40] Marcos`.

### 6.1 `POST /api/v1/webhooks`: cadastrar webhook

Campos: `url`, lista de status e `customerId` no body; a secret é gerada pela plataforma e devolvida na criação `[09:31] Marcos`, `[09:32] Larissa`, `[09:33] Marcos`.

```http
POST /api/v1/webhooks
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{
  "customerId": "6f1c2a9e-3b0d-4c55-9a8e-1d2f3b4c5d6e",
  "url": "https://hooks.atlascomercial.com.br/oms",
  "events": ["SHIPPED", "DELIVERED"]
}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "b7e3f0a2-1c4d-4e8f-9a6b-2c3d4e5f6a7b",
  "customerId": "6f1c2a9e-3b0d-4c55-9a8e-1d2f3b4c5d6e",
  "url": "https://hooks.atlascomercial.com.br/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "<secret gerada pela plataforma, exibida somente aqui>",
  "createdAt": "2026-12-07T12:00:00.000Z",
  "updatedAt": "2026-12-07T12:00:00.000Z"
}
```

| Status | Quando |
| --- | --- |
| 201 | Criado |
| 400 `VALIDATION_ERROR` | Body inválido. `url` sem `https` aparece em `details` como `WEBHOOK_INVALID_URL` (seção 7.1); `events` vazio ou com valor fora de `OrderStatus` |
| 401 `UNAUTHORIZED` | Sem token ou token inválido |
| 404 `WEBHOOK_CUSTOMER_NOT_FOUND` | `customerId` inexistente |

Validação (`webhook.schemas.ts`): `customerId: z.string().uuid()`, `url` em formato URL com protocolo `https:` `[09:23] Sofia`, `events: z.array(z.nativeEnum(OrderStatus)).min(1)`, no mesmo padrão de `src/modules/orders/order.schemas.ts`.

### 6.2 `GET /api/v1/webhooks?customerId=...`: listar webhooks de um customer

`[09:33] Bruno`

```http
GET /api/v1/webhooks?customerId=6f1c2a9e-3b0d-4c55-9a8e-1d2f3b4c5d6e&page=1&pageSize=20
Authorization: Bearer eyJhbGciOi...
```

```http
HTTP/1.1 200 OK

{
  "data": [
    {
      "id": "b7e3f0a2-1c4d-4e8f-9a6b-2c3d4e5f6a7b",
      "customerId": "6f1c2a9e-3b0d-4c55-9a8e-1d2f3b4c5d6e",
      "url": "https://hooks.atlascomercial.com.br/oms",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-12-07T12:00:00.000Z",
      "updatedAt": "2026-12-07T12:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

| Status | Quando |
| --- | --- |
| 200 | Sucesso (lista vazia se não houver nenhum) |
| 400 `VALIDATION_ERROR` | `customerId` ausente ou inválido |
| 401 `UNAUTHORIZED` | Sem token |

A secret **nunca** é devolvida em listagens nem em edições.

### 6.3 `PATCH /api/v1/webhooks/:id`: editar webhook

`[09:33] Bruno`. Aceita `url`, `events` e `active` `[09:21] Bruno`, todos opcionais, com as mesmas validações de 6.1.

```http
PATCH /api/v1/webhooks/b7e3f0a2-1c4d-4e8f-9a6b-2c3d4e5f6a7b
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{ "events": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```

```http
HTTP/1.1 200 OK

{
  "id": "b7e3f0a2-1c4d-4e8f-9a6b-2c3d4e5f6a7b",
  "customerId": "6f1c2a9e-3b0d-4c55-9a8e-1d2f3b4c5d6e",
  "url": "https://hooks.atlascomercial.com.br/oms",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-12-07T12:00:00.000Z",
  "updatedAt": "2026-12-07T12:30:00.000Z"
}
```

| Status | Quando |
| --- | --- |
| 200 | Atualizado |
| 400 `VALIDATION_ERROR` | Campo inválido (inclui `WEBHOOK_INVALID_URL` em `details`) |
| 401 `UNAUTHORIZED` | Sem token |
| 404 `WEBHOOK_NOT_FOUND` | `id` inexistente `[09:28] Bruno` |

A mudança de `events` vale para as próximas mudanças de status; eventos já gravados na outbox não são afetados, porque o filtro é aplicado na inserção `[09:34] Bruno`.

### 6.4 `DELETE /api/v1/webhooks/:id`: remover webhook

`[09:33] Bruno`

```http
DELETE /api/v1/webhooks/b7e3f0a2-1c4d-4e8f-9a6b-2c3d4e5f6a7b
Authorization: Bearer eyJhbGciOi...
```

```http
HTTP/1.1 204 No Content
```

| Status | Quando |
| --- | --- |
| 204 | Removido (padrão dos `delete` em `src/modules/customers/customer.controller.ts`) |
| 401 `UNAUTHORIZED` | Sem token |
| 404 `WEBHOOK_NOT_FOUND` | `id` inexistente |

O que acontece com eventos `PENDING` de um endpoint removido ou desativado é **PENDENTE (P-06)**.

### 6.5 `POST /api/v1/webhooks/:id/secret/rotate`: rotacionar secret

`[09:21] Sofia`

```http
POST /api/v1/webhooks/b7e3f0a2-1c4d-4e8f-9a6b-2c3d4e5f6a7b/secret/rotate
Authorization: Bearer eyJhbGciOi...
```

```http
HTTP/1.1 200 OK

{
  "id": "b7e3f0a2-1c4d-4e8f-9a6b-2c3d4e5f6a7b",
  "secret": "<nova secret, exibida somente aqui>",
  "previousSecretExpiresAt": "2026-12-08T12:00:00.000Z"
}
```

| Status | Quando |
| --- | --- |
| 200 | Nova secret gerada; a anterior vale até `previousSecretExpiresAt` (24h) |
| 401 `UNAUTHORIZED` | Sem token |
| 404 `WEBHOOK_NOT_FOUND` | `id` inexistente |

### 6.6 `GET /api/v1/webhooks/:id/deliveries`: histórico de entregas

`[09:34] Marcos`: últimas entregas com sucesso ou falha, payload, resposta e tempo de resposta. Ordenado do mais recente para o mais antigo. Usa a paginação padrão, cujo `pageSize` máximo de 100 (como em `listOrdersQuerySchema`) cobre "os últimos 100".

```http
GET /api/v1/webhooks/b7e3f0a2-1c4d-4e8f-9a6b-2c3d4e5f6a7b/deliveries?page=1&pageSize=100
Authorization: Bearer eyJhbGciOi...
```

```http
HTTP/1.1 200 OK

{
  "data": [
    {
      "id": "0d9c8b7a-6f5e-4d3c-2b1a-0f9e8d7c6b5a",
      "eventId": "3c2b1a0f-9e8d-4c7b-8a6f-5e4d3c2b1a0f",
      "attempt": 2,
      "success": true,
      "requestPayload": { "event_id": "3c2b1a0f-9e8d-4c7b-8a6f-5e4d3c2b1a0f", "event_type": "order.status_changed", "...": "..." },
      "responseStatus": 200,
      "responseBody": "{\"received\":true}",
      "durationMs": 184,
      "errorCode": null,
      "createdAt": "2026-12-07T12:06:01.120Z"
    },
    {
      "id": "1e0d9c8b-7a6f-4e5d-9c3b-2a1f0e9d8c7b",
      "eventId": "3c2b1a0f-9e8d-4c7b-8a6f-5e4d3c2b1a0f",
      "attempt": 1,
      "success": false,
      "requestPayload": { "...": "..." },
      "responseStatus": null,
      "responseBody": null,
      "durationMs": 10000,
      "errorCode": "WEBHOOK_DELIVERY_TIMEOUT",
      "createdAt": "2026-12-07T12:05:01.050Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 2, "totalPages": 1 }
}
```

| Status | Quando |
| --- | --- |
| 200 | Sucesso |
| 400 `VALIDATION_ERROR` | `page`/`pageSize` inválidos |
| 401 `UNAUTHORIZED` | Sem token |
| 404 `WEBHOOK_NOT_FOUND` | `id` inexistente |

### 6.7 `POST /api/v1/admin/webhooks/dead-letter/:id/replay`: reprocessar evento da DLQ

`[09:18] Diego`, `[09:35] Diego`, somente `ADMIN` `[09:36] Larissa`.

```http
POST /api/v1/admin/webhooks/dead-letter/9a8b7c6d-5e4f-4a3b-8c2d-1e0f9a8b7c6d/replay
Authorization: Bearer <jwt de usuário ADMIN>
```

```http
HTTP/1.1 200 OK

{
  "deadLetterId": "9a8b7c6d-5e4f-4a3b-8c2d-1e0f9a8b7c6d",
  "outboxId": "5f4e3d2c-1b0a-4f9e-8d7c-6b5a4f3e2d1c",
  "eventId": "3c2b1a0f-9e8d-4c7b-8a6f-5e4d3c2b1a0f",
  "status": "PENDING",
  "replayedAt": "2026-12-08T09:00:00.000Z",
  "replayedById": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d"
}
```

| Status | Quando |
| --- | --- |
| 200 | Evento recolocado na outbox como `PENDING` |
| 401 `UNAUTHORIZED` | Sem token |
| 403 `FORBIDDEN` | Usuário sem role `ADMIN` (`requireRole('ADMIN')`) |
| 404 `WEBHOOK_DEAD_LETTER_NOT_FOUND` | `id` inexistente |
| 409 `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | Já reprocessado |

Como o ADMIN descobre o `id` da DLQ (não há endpoint de listagem definido) é **PENDENTE (P-07)**.

### 6.8 Webhook enviado ao cliente (saída)

Payload e headers definidos em `[09:43] Diego`, `[09:44] Diego` e `[09:44] Sofia`.

```http
POST https://hooks.atlascomercial.com.br/oms
Content-Type: application/json
X-Event-Id: 3c2b1a0f-9e8d-4c7b-8a6f-5e4d3c2b1a0f
X-Webhook-Id: b7e3f0a2-1c4d-4e8f-9a6b-2c3d4e5f6a7b
X-Timestamp: 2026-12-07T12:05:01.000Z
X-Signature: <HMAC-SHA256 do corpo com a secret do endpoint; codificação PENDENTE (P-03)>

{
  "event_id": "3c2b1a0f-9e8d-4c7b-8a6f-5e4d3c2b1a0f",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-07T12:05:00.412Z",
  "order_id": "d4c3b2a1-0f9e-4d8c-7b6a-5f4e3d2c1b0a",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "6f1c2a9e-3b0d-4c55-9a8e-1d2f3b4c5d6e",
  "total_cents": 15990
}
```

| Header | Conteúdo | Origem |
| --- | --- | --- |
| `Content-Type` | `application/json` | `[09:44] Diego` |
| `X-Event-Id` | UUID do evento, para deduplicação | `[09:25] Diego` |
| `X-Webhook-Id` | `id` do endpoint cadastrado | `[09:44] Sofia` |
| `X-Timestamp` | Momento do envio (de cada tentativa), para detecção de replay pelo cliente | `[09:44] Diego` |
| `X-Signature` | HMAC-SHA256 do corpo | `[09:20] Sofia`, `[09:22] Sofia` |

Campos do payload:
- `timestamp` é o momento da mudança, gravado no snapshot.
- `order_number` segue o formato `ORD-000123` gerado em `OrderService.reserveOrderNumber`.
- Valores de status vêm do enum `OrderStatus` de `prisma/schema.prisma`.
- Os itens não são enviados; o cliente consulta `GET /orders/:id` se precisar `[09:43] Diego`.
- Outros campos da order além de `total_cents` não foram listados nominalmente ("tipo `total_cents`") e não entram até decisão.
- Versionamento do payload e do `event_type` é **PENDENTE (Q-12)**.

Resposta esperada do cliente: qualquer 2xx confirma a entrega. Qualquer outra resposta, ou nenhuma resposta em 10s, é tratada como falha e vai para retry `[09:42] Diego`. Como `X-Signature` cobre só o corpo `[09:22] Sofia`, o `X-Timestamp` não é autenticado pela assinatura; isso fica registrado para a revisão de segurança (seção 12, R-06).

## 7. Matriz de erros

Erros novos são subclasses de `AppError` (`src/shared/errors/app-error.ts`) ou das classes de `src/shared/errors/http-errors.ts`, num arquivo `src/modules/webhooks/webhook.errors.ts` **(novo)**, todos com prefixo `WEBHOOK_` `[09:28] Bruno`, `[09:29] Larissa`. `NotFoundError` fixa o código `NOT_FOUND`, então os 404 do módulo estendem `AppError` diretamente para carregar códigos próprios.

### 7.1 Erros da API (respostas HTTP)

| Código | HTTP | Classe base | Quando | Origem |
| --- | --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | `AppError` | `:id` de webhook inexistente | `[09:28] Bruno` |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | `AppError` | `customerId` do body não existe | `[09:32] Larissa` + padrão `NotFoundError('Customer')` em `customer.service.ts` |
| `WEBHOOK_INVALID_URL` | 400 | Zod, via `ValidationError` | URL sem `https` ou mal formada | `[09:23] Sofia`, `[09:28] Bruno` |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `AppError` | `:id` da DLQ inexistente | `[09:18] Diego` |
| `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | `ConflictError` | Replay de item já reprocessado | Derivado da auditoria `[09:36] Sofia` |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | `UnprocessableEntityError` | Payload acima de 64KB na publicação; desfaz a mudança de status e retorna 422 no `PATCH /orders/:id/status` | `[09:23] Sofia`, `[09:24] Larissa`, `[09:40] Bruno` |
| `VALIDATION_ERROR`, `UNAUTHORIZED`, `FORBIDDEN` | 400, 401, 403 | Existentes | Reutilizados sem alteração | `[09:29] Bruno`, `[09:36] Larissa` |

**`WEBHOOK_INVALID_URL` e o middleware de validação:** a regra `https` fica no schema Zod `[09:23] Sofia`. Como `validate.middleware.ts` converte todo `ZodError` em `ValidationError` (`VALIDATION_ERROR`), o código específico vai na mensagem do item em `details`. Assim os middlewares existentes não mudam `[09:29] Bruno`:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [{ "path": "url", "message": "WEBHOOK_INVALID_URL: a URL deve usar https" }]
  }
}
```

### 7.2 Falhas de entrega (registradas em `lastError`, `webhook_deliveries.errorCode` e na DLQ)

| Código | Condição | Efeito | Origem |
| --- | --- | --- | --- |
| `WEBHOOK_DELIVERY_TIMEOUT` | Sem resposta em 10s | Retry | `[09:42] Diego` |
| `WEBHOOK_DELIVERY_HTTP_ERROR` | Resposta não 2xx (status em `responseStatus`) | Retry | `[09:15] Diego` |
| `WEBHOOK_DELIVERY_NETWORK_ERROR` | DNS, conexão recusada, erro de TLS | Retry | `[09:15] Diego` |
| `WEBHOOK_SECRET_REQUIRED` | Endpoint sem secret válida no momento de assinar (inconsistência de dados) | Não envia; conta como falha | Código citado em `[09:28] Bruno`; como a secret é sempre gerada pela plataforma `[09:31] Marcos`, só ocorre por inconsistência |
| `WEBHOOK_MAX_ATTEMPTS_EXCEEDED` | Falhou após o envio inicial e os 5 retries | Move para a DLQ | `[09:15] Diego`, `[09:17] Larissa` |

## 8. Estratégias de resiliência

### 8.1 Timeouts

- **Chamada HTTP:** `WEBHOOK_HTTP_TIMEOUT_MS = 10000` `[09:42] Diego`, aplicado com `AbortSignal.timeout` no `fetch` nativo do Node 20 (sem dependência nova, `[09:29] Bruno`).
- **Transação de `changeStatus`:** ganha uma consulta indexada e um `createMany`. A latência aceitável não foi discutida (questão em aberto do [ADR-001](adrs/ADR-001-outbox-no-mysql.md)) e deve ser medida (seção 9).

### 8.2 Retries e backoff

Seção 5.3. Sem retry indefinido `[09:15] Diego`; sem número menor que 5 `[09:16] Diego`.

### 8.3 Fallback

- **Fallback ativo:** não existe nesta fase. O aviso por email está fora de escopo `[09:37] Larissa`.
- **Para o cliente:** o pedido continua consultável por `GET /orders/:id` `[09:43] Diego`.
- **Para a operação:** o que esgota as tentativas fica na DLQ para replay manual `[09:18] Diego`.

### 8.4 Isolamento e ciclo de vida do worker

- A API e o worker são processos separados: uma falha ou reinício de um não derruba o outro `[09:11] Diego`. Com o worker parado, os eventos se acumulam como `PENDING` e saem quando ele volta, porque a outbox é persistente.
- **Desligamento** (padrão de `src/server.ts`): em `SIGINT`/`SIGTERM`, o worker para de agendar ticks, espera as chamadas em andamento (no máximo o timeout de 10s), chama `prisma.$disconnect()` e encerra.
- **Uma única instância:** subir duas quebra a ordem por pedido `[09:12] Diego`. O deploy precisa garantir réplica única.

### 8.5 Idempotência

At-least-once `[09:24] Diego`. Um envio pode ser repetido, por exemplo quando o cliente processa o evento mas responde depois de 10s, ou quando o worker cai entre o envio e a gravação de `DELIVERED`. O cliente deduplica por `X-Event-Id` `[09:25] Diego`.

### 8.6 Cliente lento

Com `WEBHOOK_CONCURRENCY = 1`, cada tentativa contra um cliente lento ocupa o worker por até 10s e atrasa os demais ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md), **PENDENTE (Q-06)**). A métrica `webhook_worker_batch_duration_ms` (seção 9.2) é o sinal para acompanhar.

### 8.7 Parâmetros de configuração (`src/config/env.ts`)

Adicionados ao `envSchema` com Zod, como as variáveis existentes:

| Variável | Valor | Origem |
| --- | --- | --- |
| `WEBHOOK_POLL_INTERVAL_MS` | `2000` | `[09:09] Diego`, `[09:10] Larissa` |
| `WEBHOOK_HTTP_TIMEOUT_MS` | `10000` | `[09:42] Diego` |
| `WEBHOOK_MAX_PAYLOAD_BYTES` | `65536` | `[09:24] Diego`, `[09:24] Larissa` |
| `WEBHOOK_BATCH_SIZE` | **PENDENTE (P-01)**: "batch pequeno" | `[09:08] Diego` |
| `WEBHOOK_CONCURRENCY` | **PENDENTE (Q-06)**: `1` equivale a envio sequencial | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| `WEBHOOK_DELIVERY_RESPONSE_MAX_BYTES` | **PENDENTE (P-08)**: trecho guardado do corpo da resposta | `[09:34] Marcos` |

A sequência de backoff e a janela de 24h da rotação são constantes no código, porque foram decididas `[09:17] Larissa`, `[09:21] Sofia`.

## 9. Observabilidade

O projeto já tem logs estruturados (Pino) e `X-Request-Id`, mas não tem métricas nem tracing (`docs/adrs/_processo/mapping.md`). Nenhuma ferramenta nova é introduzida nesta fase `[09:29] Bruno`. Métricas e correlação partem dos logs.

### 9.1 Logs

Logger existente (`src/shared/logger/index.ts`). O worker usa `logger.child({ component: 'webhook-worker' })`, porque o `base.service` atual é fixo em `order-management-api`.

| Evento (`msg`) | Processo | Campos principais |
| --- | --- | --- |
| `webhook_event_enqueued` | API | `eventId`, `orderId`, `toStatus`, `endpoints` (quantidade), `correlationId` |
| `webhook_delivery_attempt` | Worker | `outboxId`, `eventId`, `webhookEndpointId`, `attempt` |
| `webhook_delivery_succeeded` | Worker | + `responseStatus`, `durationMs`, `latencyMs` (desde a mudança de status) |
| `webhook_delivery_failed` | Worker | + `errorCode`, `responseStatus`, `nextAttemptAt` |
| `webhook_moved_to_dead_letter` | Worker | `outboxId`, `deadLetterId`, `failureReason` |
| `webhook_dead_letter_replayed` | API | `deadLetterId`, `newOutboxId`, `adminUserId`, `requestId` (auditoria `[09:36] Sofia`) |
| `webhook_secret_rotated` | API | `webhookEndpointId`, `userId`, `previousSecretExpiresAt` |
| `webhook_worker_batch` | Worker | `size`, `durationMs`, `delivered`, `failed` |

**A secret não pode aparecer em logs:** já houve vazamento de secret em log de um cliente `[09:22] Diego`. A lista `redactPaths` de `src/shared/logger/index.ts` não cobre `secret`, então é preciso acrescentar `'*.secret'` e `'*.previousSecret'`.

### 9.2 Métricas

Derivadas dos logs acima; a ferramenta de exportação fica **PENDENTE (P-09)**. Cada métrica acompanha um requisito:

| Métrica | Tipo | Mede | Requisito |
| --- | --- | --- | --- |
| `webhook_delivery_latency_ms` | Histograma | Tempo da mudança de status até a entrega com sucesso | < 10s `[09:02] Marcos` |
| `webhook_outbox_pending` | Gauge | Linhas `PENDING` vencidas (`nextAttemptAt <= now`) | Worker dando conta da fila `[09:07] Bruno` |
| `webhook_outbox_oldest_pending_age_ms` | Gauge | Idade do `PENDING` vencido mais antigo; alto = worker parado | `[09:11] Diego` |
| `webhook_delivery_attempts_total{result}` | Contador | Tentativas por resultado (`success`, `timeout`, `http_error`, `network_error`) | `[09:15] Diego`, `[09:42] Diego` |
| `webhook_delivery_http_duration_ms` | Histograma | Duração da chamada HTTP | Timeout de 10s `[09:42] Diego` |
| `webhook_worker_batch_duration_ms` | Histograma | Duração de cada lote | Bloqueio por cliente lento (Q-06) |
| `webhook_dead_letter_total` | Contador | Eventos movidos para a DLQ | `[09:18] Diego` |
| `webhook_dead_letter_replays_total` | Contador | Replays executados | `[09:36] Sofia` |
| `order_change_status_duration_ms` | Histograma | Duração de `changeStatus` antes e depois da feature | Impacto na transação ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)) |

As últimas também servem de base para a decisão adiada sobre rate limiting `[09:39] Larissa` e sobre o aviso por email "depois que a gente medir o impacto" `[09:37] Larissa`.

### 9.3 Tracing (correlação)

Sem biblioteca de tracing distribuído no projeto. A correlação ponta a ponta usa os identificadores que já existem:

1. `requestLogger` (`src/middlewares/request-logger.middleware.ts`) atribui `req.id` / `X-Request-Id` ao `PATCH /orders/:id/status`.
2. `OrderController.changeStatus` repassa `req.id` para `changeStatus`, que grava em `webhook_outbox.correlationId`.
3. O worker inclui `correlationId`, `eventId` e `outboxId` em todos os logs; `webhook_deliveries` guarda `eventId`.

Assim, uma busca por `correlationId` ou `eventId` reconstrói o caminho requisição → evento → tentativas → DLQ → replay. Adotar tracing distribuído (por exemplo OpenTelemetry) fica **PENDENTE (P-09)**.

## 10. Integração com o sistema existente

| Arquivo | Como o módulo se integra |
| --- | --- |
| `src/modules/orders/order.service.ts` | **Ponto crítico.** Em `changeStatus`, dentro do `$transaction` e depois de `tx.orderStatusHistory.create(...)`, chamar `publishWebhookEvent(tx, order, from, to)` `[09:41] Bruno`. O `order` já carregado no início da transação tem `customerId`, `orderNumber` e `totalCents`, suficientes para o payload. Erros da função propagam e desfazem a transação `[09:40] Bruno`. O construtor de `OrderService` não muda `[09:41] Diego`. A assinatura de `changeStatus` ganha um parâmetro opcional `correlationId` (seção 9.3). |
| `src/modules/orders/order.controller.ts` | `changeStatus` passa `req.id` como `correlationId`. |
| `src/modules/orders/order.status.ts` | Fonte dos valores válidos para `events`: só status alcançáveis por `canTransition` geram evento. `PENDING` nunca é destino de transição (ver P-04). |
| `src/modules/orders/order.schemas.ts` | Modelo para `webhook.schemas.ts`: `z.nativeEnum(OrderStatus)`, `z.string().uuid()` e paginação com `pageSize` máximo de 100. |
| `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts` | Base de `src/modules/webhooks/webhook.errors.ts` **(novo)** (seção 7) `[09:28] Bruno`. |
| `src/middlewares/error.middleware.ts` | **Sem alteração:** já serializa `AppError` e `ZodError` no formato padrão `[09:29] Bruno`. |
| `src/middlewares/auth.middleware.ts` | `authenticate` em todas as rotas do módulo; `requireRole('ADMIN')` na rota de replay `[09:36] Larissa`. Hoje `requireRole` só é usado em `src/modules/users/user.routes.ts`, que serve de exemplo. |
| `src/middlewares/validate.middleware.ts` | Validação de body, query e params dos novos endpoints, sem alteração. |
| `src/middlewares/request-logger.middleware.ts` | Origem do `correlationId` (seção 9.3), sem alteração. |
| `src/shared/logger/index.ts` | Reutilizado pela API e pelo worker `[09:29] Bruno`. **Alteração:** incluir `'*.secret'` e `'*.previousSecret'` em `redactPaths`. |
| `src/shared/http/response.ts` | `paginated(...)` nas listagens 6.2 e 6.6. |
| `src/app.ts` | Em `buildControllers`, instanciar `WebhookRepository`, `WebhookService` e `WebhookController` (e o controller admin), seguindo a composição manual dos demais módulos `[09:30] Larissa`. |
| `src/routes/index.ts` | Incluir os controllers no tipo `Controllers` e montar `router.use('/webhooks', ...)` e `router.use('/admin/webhooks', ...)`. |
| `src/server.ts` | Modelo para `src/worker.ts` **(novo)** (bootstrap, `SIGINT`/`SIGTERM`, `prisma.$disconnect()`) `[09:11] Larissa`. |
| `src/config/database.ts` | O worker importa `prisma` / `createPrismaClient()`. Como é outro processo Node, a instância é separada, com a mesma `DATABASE_URL` `[09:30] Bruno`. |
| `src/config/env.ts` | Novas variáveis `WEBHOOK_*` no `envSchema` (seção 8.7). |
| `prisma/schema.prisma` | Novos modelos (seção 4), enum `WebhookOutboxStatus` e a relação `webhookEndpoints` em `Customer`. Migration nova em `prisma/migrations/`. |
| `package.json` | Scripts `worker` e `worker:dev` **(novos)** (`node --env-file=.env dist/worker.js` / `tsx watch --env-file=.env src/worker.ts`), no padrão de `start`/`dev` `[09:11] Larissa`. |
| `tests/helpers/factories.ts`, `tests/orders.test.ts` | Base para `tests/webhooks.test.ts` **(novo)** (`getTestApp`, `createTestUser`, `loginAndGetToken`) e para os novos casos em `orders.test.ts` (seção 11). |

**Arquivos novos** em `src/modules/webhooks/` **(novo)** `[09:27] Bruno`, `[09:28] Bruno`, todos **(novos)**:
- `webhook.routes.ts`, `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.schemas.ts` e `webhook.errors.ts`;
- `webhook.publisher.ts`, com `publishWebhookEvent`;
- `webhook.signer.ts`, com o HMAC e a geração de secret;
- `webhook.processor.ts`, com a lógica do worker (um dos dois nomes sugeridos em `[09:28] Bruno`; o outro era `webhook.worker.ts`);
- `admin-webhook.routes.ts` e o controller admin.

Fora do módulo, `src/worker.ts` **(novo)** é o entry-point do worker.

## 11. Critérios de aceite técnicos

| ID | Critério | Origem |
| --- | --- | --- |
| CA-01 | Mudar o status de um pedido cujo customer tem webhook ativo interessado gera uma linha `PENDING` por endpoint, na mesma transação | `[09:40] Bruno` |
| CA-02 | Se a gravação na outbox falhar, o status do pedido, o histórico e o estoque ficam como estavam | `[09:40] Bruno`, `[09:41] Diego` |
| CA-03 | Nenhuma linha é gravada quando nenhum endpoint do customer quer o status de destino | `[09:34] Bruno` |
| CA-04 | O payload gravado não muda se o pedido for alterado depois | `[09:52] Larissa` |
| CA-05 | Com worker rodando e cliente respondendo 2xx, a entrega ocorre em até 10s após a mudança | `[09:02] Marcos`, `[09:10] Larissa` |
| CA-06 | O request enviado tem os 5 headers da seção 6.8; `X-Signature` confere com o HMAC-SHA256 do corpo com a secret do endpoint | `[09:44] Diego`, `[09:44] Sofia`, `[09:22] Sofia` |
| CA-07 | Resposta não 2xx ou sem resposta em 10s agenda retry na sequência 1m/5m/30m/2h/12h; após a última falha, o evento vai para `webhook_dead_letter` com motivo | `[09:17] Larissa`, `[09:18] Diego`, `[09:42] Diego` |
| CA-08 | `POST /webhooks` com URL `http://` retorna 400 com `WEBHOOK_INVALID_URL` em `details` | `[09:23] Sofia` |
| CA-09 | A secret é devolvida somente na criação e na rotação; nunca em listagens nem em logs | `[09:31] Marcos`, `[09:22] Diego` |
| CA-10 | Depois da rotação, a secret anterior é aceita por 24h e recusada depois | `[09:21] Sofia` |
| CA-11 | Replay por `OPERATOR` retorna 403; por `ADMIN`, recoloca o evento como `PENDING` e grava o log de auditoria com o usuário | `[09:36] Sofia`, `[09:36] Larissa` |
| CA-12 | `GET /webhooks/:id/deliveries` devolve sucesso ou falha, payload, resposta e duração das tentativas, da mais recente para a mais antiga | `[09:34] Marcos` |
| CA-13 | Payload acima de 64KB não é enviado e retorna `WEBHOOK_PAYLOAD_TOO_LARGE` | `[09:23] Sofia`, `[09:24] Larissa` |
| CA-14 | Reiniciar a API não interrompe o worker, e vice-versa; eventos acumulados durante a parada do worker são entregues quando ele volta | `[09:11] Diego` |
| CA-15 | Nenhuma alteração em `src/middlewares/error.middleware.ts`; todos os erros novos usam prefixo `WEBHOOK_` | `[09:29] Bruno`, `[09:29] Larissa` |

Os testes de integração seguem o padrão Vitest + Supertest de `tests/` (`vitest.config.ts`, banco real, `fileParallelism: false`). O worker é testado chamando o processador diretamente contra um servidor HTTP local de teste, sem subir o processo. A revisão de segurança de Sofia (HMAC e geração de secret) é condição para o deploy `[09:46] Sofia`.

## 12. Riscos e mitigação

| ID | Risco | Mitigação | Origem |
| --- | --- | --- | --- |
| R-01 | Cliente lento bloqueia o worker e estoura os 10s para os demais | Parâmetro `WEBHOOK_CONCURRENCY` pronto; decisão em Q-06; métrica `webhook_worker_batch_duration_ms` | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| R-02 | Evento em retry chega fora de ordem | Decisão em Q-07; o payload traz `from_status`/`to_status` e `timestamp` para o cliente reordenar | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md), `[09:43] Diego` |
| R-03 | Mais de uma instância do worker quebra a ordem por pedido | Deploy com réplica única; documentar no runbook | `[09:12] Diego` |
| R-04 | A transação de `changeStatus` fica mais lenta | Consulta indexada (`customerId, active`), `createMany`; medir `order_change_status_duration_ms` | `[09:04] Bruno` |
| R-05 | Secret vazada em log | `redactPaths` para `secret`; secret só nas respostas de criação e rotação | `[09:22] Diego` |
| R-06 | `X-Timestamp` não é coberto pela assinatura, o que limita a detecção de replay | Levar para a revisão de segurança junto com P-03 | `[09:22] Sofia`, `[09:44] Diego` |
| R-07 | Cliente não deduplica e processa o evento duas vezes | `X-Event-Id` estável; documentação em destaque no portal | `[09:25] Sofia`, `[09:26] Marcos` |
| R-08 | Crescimento contínuo da outbox e do histórico de entregas | Índices por `status`/`createdAt`; o arquivamento é uma fase futura | `[09:08] Diego` |
| R-09 | Worker parado sem ninguém perceber | Alerta em `webhook_outbox_oldest_pending_age_ms` | `[09:11] Diego` |
| R-10 | Prazo (Atlas até o fim de novembro) | Três sprints com a revisão de segurança incluída; reservar dois dias úteis para Sofia | `[09:45] Marcos`, `[09:46] Larissa`, `[09:46] Sofia` |

## 13. Pendências específicas deste FDD

Pontos de implementação que nem a reunião nem o RFC resolvem. Devem ser levados à revisão do RFC junto com Q-06 a Q-12.

| ID | Pendência | Onde aparece |
| --- | --- | --- |
| P-01 | Valor de `WEBHOOK_BATCH_SIZE` ("batch pequeno" `[09:08] Diego`) | 5.2, 8.7 |
| P-02 | Recuperação de linhas `PROCESSING` órfãs após queda do worker | 5.2 |
| P-03 | Codificação do `X-Signature` (hex ou base64, prefixo de algoritmo) | 5.5, 6.8 |
| P-04 | Se a criação do pedido (status inicial `PENDING`) também deve gerar evento | 5.1, 10 |
| P-05 | Nova rotação de secret dentro da janela de 24h | 5.5 |
| P-06 | Eventos pendentes de endpoint removido ou desativado | 6.4 |
| P-07 | Como o ADMIN lista os itens da DLQ (não há endpoint definido) | 6.7 |
| P-08 | Quanto do corpo da resposta do cliente guardar no histórico | 4.4, 8.7 |
| P-09 | Ferramenta de métricas e de tracing distribuído | 9.2, 9.3 |

## 14. Dependências e compatibilidade

**Dependências**

- **Runtime e bibliotecas:** nenhuma dependência nova.
  - HTTP: `fetch` e `AbortSignal.timeout` nativos do Node >= 20 (`engines` em `package.json`).
  - HMAC e geração de secret: `crypto` nativo.
  - UUID: `uuid` 11, já instalado.
  - Validação: `zod`, já instalado.
  - Banco: Prisma e MySQL existentes `[09:07] Diego`.
- **Infraestrutura:** `docker-compose.yml` não muda. O worker usa o mesmo MySQL `[09:11] Diego`. No deploy, entra um segundo processo com réplica única (R-03).
- **Pessoas e processos:**
  - Revisão de segurança de Sofia antes do deploy `[09:46] Sofia`.
  - Documentação no portal de desenvolvedor feita por Marcos, incluindo o at-least-once em destaque `[09:26] Marcos`, `[09:40] Marcos`.

**Compatibilidade**

- **Endpoints existentes:** não mudam de contrato. `PATCH /orders/:id/status` continua com a mesma resposta; o único efeito novo é o erro 422 `WEBHOOK_PAYLOAD_TOO_LARGE` (seção 7.1).
- **Banco:** a migration só adiciona tabelas, um enum e uma relação, sem alterar colunas existentes.
- **Sem webhooks cadastrados:** `publishWebhookEvent` faz só a consulta de endpoints e retorna; o comportamento atual é preservado.
- **Contrato público:** depois de publicado no portal, mudar campos ou headers do webhook (6.8) é breaking change para os clientes ([ADR-006](adrs/ADR-006-contrato-http-do-webhook.md)); o versionamento é Q-12.
