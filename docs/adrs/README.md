# Architectural Decision Records

Este diretório reúne os ADRs (Architectural Decision Records) do Sistema de Webhooks de Notificação de Pedidos. Cada arquivo registra uma decisão no formato MADR, com Status, Contexto, Decisão, Alternativas consideradas e Consequências. O nome segue o padrão `ADR-NNN-titulo-em-kebab-case.md`.

| ADR | Decisão | Status |
| --- | --- | --- |
| [ADR-001](ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL, na mesma transação do `changeStatus` | Aceito |
| [ADR-002](ADR-002-worker-separado-em-polling.md) | Worker em processo separado, polling a cada 2s, instância única | Aceito |
| [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md) | 5 retentativas com backoff 1m/5m/30m/2h/12h e DLQ em tabela separada | Aceito |
| [ADR-004](ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint e rotação com 24h de transição | Aceito |
| [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com deduplicação por `X-Event-Id` | Aceito |
| [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões do projeto (módulos, AppError, `WEBHOOK_*`, Pino, `requireRole`) | Aceito |
| [ADR-007](ADR-007-payload-snapshot-e-filtro-na-insercao.md) | Payload em snapshot e filtro de eventos aplicados na inserção da outbox | Aceito |
