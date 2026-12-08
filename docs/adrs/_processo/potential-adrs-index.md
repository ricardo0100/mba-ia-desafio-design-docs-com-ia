# Índice de ADRs Potenciais

## Progresso da Análise

### Módulos analisados
- **WEBHOOKS**: Webhooks de Notificação de Pedidos (PLANEJADO, sem código; fonte: `docs/context/TRANSCRICAO.md`) - 2026-12-07 - 7 de alta prioridade, 0 de média

### Análise pendente
- APP, CONFIG, HTTP-MW, SHARED, AUTH, USERS, CUSTOMERS, PRODUCTS, ORDERS, DATA, TEST, INFRA

## Alta Prioridade (must-document/)

### Módulo: WEBHOOKS
| Título | Categoria | Score | Arquivo |
|---|---|---|---|
| Transactional Outbox no MySQL dentro da transação de `changeStatus` (inclui snapshot e filtro na inserção) | Arquitetura / Dados | 145 | [link](./potential-adrs/must-document/WEBHOOKS/outbox-transacional-mysql-na-transacao-de-status.md) |
| Worker em processo separado, polling de 2s e ordenação por `order_id` (single-worker) | Arquitetura | 135 | [link](./potential-adrs/must-document/WEBHOOKS/worker-separado-polling-2s-ordenacao-por-order-id.md) |
| Assinatura HMAC-SHA256, secret por endpoint e rotação com grace de 24h | Segurança | 130 | [link](./potential-adrs/must-document/WEBHOOKS/assinatura-hmac-sha256-secret-por-endpoint-com-rotacao.md) |
| Retry com backoff (5 tentativas) e DLQ em tabela separada com replay ADMIN | Confiabilidade | 125 | [link](./potential-adrs/must-document/WEBHOOKS/politica-retry-backoff-e-dead-letter-com-replay-admin.md) |
| Entrega at-least-once com `X-Event-Id` | Contrato de integração | 115 | [link](./potential-adrs/must-document/WEBHOOKS/entrega-at-least-once-com-x-event-id.md) |
| Reuso dos padrões do projeto no módulo `webhooks` | Convenções | 110 | [link](./potential-adrs/must-document/WEBHOOKS/reuso-de-padroes-do-projeto-no-modulo-webhooks.md) |
| Contrato HTTP do webhook (payload, headers, timeout 10s) | Contrato de integração | 105 | [link](./potential-adrs/must-document/WEBHOOKS/contrato-http-do-webhook-payload-headers-e-timeout.md) |

## Média Prioridade (consider/)

Nenhum.

## Resumo
- Alta prioridade: 7 ADRs
- Média prioridade: 0 ADRs
- Total: 7 ADRs
- Módulos analisados: 1 de 13

## Itens fora de escopo/adiados (não viraram ADR)
Email ao cliente, rate limiting de saída, dashboard visual, múltiplos workers, arquivamento da outbox, endurecimento de autorização do CRUD (ver `mapping.md`, "Descartado ou adiado").
