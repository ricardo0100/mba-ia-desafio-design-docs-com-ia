# ADR-007: Payload em snapshot e filtro de eventos aplicados na inserção da outbox

- **Status:** Aceito
- **Data:** reunião técnica de quinta-feira, 09:00 (filtro decidido às [09:34]; snapshot às [09:52])
- **Decisores:** Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma)
- **Consultados:** Marcos (PM)

## Contexto

Ao inserir o evento na outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), há duas perguntas a responder:

1. **O que guardar:** o payload já montado ou só o `order_id`, montando o payload na hora do envio ([09:51] Bruno)? Como o retry pode durar até cerca de 15h ([ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md)), o pedido pode mudar de novo entre a geração e a entrega do evento.
2. **Onde filtrar:** cada webhook assina só alguns status, por exemplo apenas `SHIPPED` e `DELIVERED` ([09:33] Marcos). O filtro pode ser aplicado na inserção ou no envio ([09:34] Diego)?

Os status possíveis são os do enum `OrderStatus` (`prisma/schema.prisma`), regidos pela máquina de estados em `src/modules/orders/order.status.ts`.

## Decisão

1. **Snapshot na inserção:** o payload é montado e gravado no momento em que o evento entra na outbox, dentro da transação de `changeStatus`. Assim, ele reflete o estado do pedido no instante da mudança ([09:52] Larissa, [09:52] Diego, [09:52] Bruno).
2. **Payload enxuto:** contém `event_id`, `event_type` (`order.status_changed`), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos do pedido, como `total_cents`. **Os itens não entram.** Se o cliente quiser detalhes, consulta `GET /orders/:id` ([09:43] Diego, [09:44] Bruno).
3. **Limite de 64KB:** um payload maior gera erro, nunca é truncado ([09:23] Sofia, [09:24] Diego, [09:24] Larissa).
4. **Filtro na inserção:** só são considerados os webhooks ativos do customer do pedido que assinam o `to_status`. Se nenhum assina, **nada é inserido** ([09:34] Bruno, [09:34] Diego).
5. **Uma linha por par (evento, webhook):** cada webhook que passa no filtro recebe sua própria linha na outbox, com o mesmo `event_id` ([ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)). *Nota de interpretação:* a reunião não detalhou esse ponto. A escolha decorre do filtro por endpoint ([09:34]) e do header `X-Webhook-Id`, que existe para clientes com vários cadastros ([09:44] Sofia). Ela permite que retry, DLQ e histórico sejam independentes por endpoint.

## Alternativas consideradas

### A1. Guardar só o `order_id` e montar o payload no envio, descartada

- **Prós:** linhas menores na outbox; o payload traz o estado mais recente.
- **Contras:**
  - Um evento `PAID→PROCESSING` reenviado depois que o pedido já está `SHIPPED` mostraria dados que não correspondem à transição.
  - Larissa chamou esse cenário de "caso esquisito" ([09:52] Larissa).

### A2. Filtrar na hora do envio, descartada

- **Prós:** uma mudança no filtro passaria a valer também para eventos já enfileirados.
- **Contras:**
  - Gera linhas inúteis para eventos que ninguém vai receber.
  - A inserção economiza linhas na tabela ([09:34] Bruno).

### A3. Incluir os itens do pedido no payload, descartada

- **Prós:** o cliente não precisaria de uma segunda chamada.
- **Contras:** aumenta o payload sem necessidade ([09:43] Diego).

## Consequências

### Positivas

- O evento é fiel ao momento da transição, mesmo com retry de horas.
- A outbox só guarda eventos que alguém vai receber.
- O worker não consulta pedidos: ele apenas assina e envia o payload pronto.
- Retry e DLQ independentes por endpoint: um cadastro com problema não atrasa os outros.

### Negativas

- A transação de `changeStatus` fica um pouco maior: precisa ler os webhooks do customer e montar o payload.
- Mudanças no filtro de um webhook **não afetam** eventos já enfileirados.
- O payload é duplicado em cada linha quando o customer tem vários webhooks.
- O cliente precisa fazer uma chamada extra para obter os itens do pedido.

### Trade-off

Aceita-se fazer mais trabalho na transação e repetir o payload em troca de eventos fiéis ao momento da mudança e de um worker simples, que só assina e envia.

## Referências

- Transcrição: [09:23]–[09:24], [09:33]–[09:34], [09:43]–[09:45], [09:51]–[09:52]
- Código: `prisma/schema.prisma` (`OrderStatus`, `Order`), `src/modules/orders/order.status.ts`, `src/modules/orders/order.service.ts`
- Relacionados: [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)
