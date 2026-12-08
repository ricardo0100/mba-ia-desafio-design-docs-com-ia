# Architectural Decision Records

Este diretório armazena os ADRs (Architectural Decision Records) do projeto, um arquivo por decisão,
nomeados como `ADR-NNN-titulo-em-kebab-case.md` (formato MADR adaptado, em pt-BR).

## Sistema de Webhooks de Notificação de Pedidos

| ADR | Decisão | Status |
| --- | --- | --- |
| [ADR-001](ADR-001-outbox-no-mysql.md) | Outbox transacional no MySQL dentro da transação de mudança de status | Aceito |
| [ADR-002](ADR-002-worker-separado-em-polling.md) | Worker em processo separado com polling de 2s (single-worker, ordenação por `order_id`) | Aceito |
| [ADR-003](ADR-003-retry-com-backoff-e-dlq.md) | Retry com backoff 1m/5m/30m/2h/12h, DLQ em tabela separada e replay ADMIN | Aceito |
| [ADR-004](ADR-004-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com deduplicação no cliente via `X-Event-Id` | Aceito |
| [ADR-005](ADR-005-autenticacao-hmac-sha256-por-endpoint.md) | Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h | Aceito |
| [ADR-006](ADR-006-contrato-http-do-webhook.md) | Contrato HTTP do webhook: payload enxuto, headers e timeout de 10s | Aceito |
| [ADR-007](ADR-007-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões existentes do projeto no módulo de webhooks | Aceito |

## Artefatos do processo

[`_processo/`](_processo/) guarda os artefatos intermediários gerados pelo plugin `adrs-management`
(mapeamento do codebase, ADRs potenciais e índice). Eles registram como os ADRs foram produzidos
e não são a fonte de verdade: em caso de divergência, valem os ADRs deste diretório.
