# ADR Potencial: Reuso dos padrões do projeto no módulo `webhooks` (módulo em camadas, AppError com `WEBHOOK_*`, Pino, error middleware, Zod, `requireRole`)

**Módulo**: WEBHOOKS (integra APP, HTTP-MW, SHARED, CONFIG)
**Categoria**: Arquitetura / Convenções
**Prioridade**: Must Document (Score: 110)
**Data de Identificação**: 2026-12-07

> Módulo PLANEJADO: padrões citados na reunião; caminhos abaixo foram verificados no repositório. Sem histórico git relevante para o módulo.

---

## O que foi identificado

Larissa fechou a decisão de "reuso máximo do que já existe": `AppError`, Pino, error middleware, padrão de módulos, padrão de schemas Zod, padrão de códigos de erro; webhook será um módulo igual aos outros [09:30] Larissa. Detalhes:
- Módulo `src/modules/webhooks` com controller, service, repository, routes e schemas [09:27] Bruno.
- Erros: subclasses de `AppError` com códigos com prefixo `WEBHOOK_` (`WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`) [09:28] Bruno, [09:29] Larissa.
- Pino já é usado no projeto todo; nada novo [09:29] Bruno. O middleware de erro central já trata AppError, Zod e Prisma, sem mudanças [09:29] Bruno.
- Autorização: `requireRole` para o replay ADMIN [09:36] Larissa; `authenticate` para o CRUD, com `customer_id` no body/path, não no JWT [09:32] Larissa.
- IDs UUID [09:51] Larissa.

## Por que isso merece um ADR

- **Impacto**: determina estrutura de arquivos, tratamento de erros e autorização do novo módulo; mantém consistência com 8+ módulos existentes.
- **Trade-offs**: consistência e custo zero de nova tecnologia, ao custo de herdar limitações atuais (ex.: acesso direto a `tx.*` no ORDERS; `requireRole` com um único uso).
- **Conhecimento da equipe**: ponto de partida para quem implementar.

## Evidência encontrada

### Arquivos-chave (reais)
- [`src/modules/orders/`](../../../../../../src/modules/orders) - modelo de módulo em camadas (`order.controller.ts`, `order.service.ts`, `order.repository.ts`, `order.routes.ts`, `order.schemas.ts`).
- [`src/shared/errors/app-error.ts`](../../../../../../src/shared/errors/app-error.ts) - `AppError(message, statusCode, errorCode, details)`.
- [`src/shared/errors/http-errors.ts`](../../../../../../src/shared/errors/http-errors.ts) - subclasses (`NotFoundError`, `ConflictError`, `InvalidStatusTransitionError`, `InsufficientStockError`...) com códigos estáveis.
- [`src/shared/logger/index.ts`](../../../../../../src/shared/logger/index.ts) - logger Pino.
- [`src/middlewares/error.middleware.ts`](../../../../../../src/middlewares/error.middleware.ts) - mapeia AppError, ZodError e erros Prisma.
- [`src/middlewares/validate.middleware.ts`](../../../../../../src/middlewares/validate.middleware.ts) - validação Zod por rota.
- [`src/middlewares/auth.middleware.ts`](../../../../../../src/middlewares/auth.middleware.ts) - `authenticate` e `requireRole` (linha ~49).
- [`src/app.ts`](../../../../../../src/app.ts) e [`src/routes/index.ts`](../../../../../../src/routes/index.ts) - composition root (`buildControllers`, `buildApiRouter`) que receberão o novo módulo.

### Evidência de código (existente)
```ts
// src/shared/errors/app-error.ts
constructor(message: string, statusCode: number, errorCode: string, details?: ErrorDetails)
// src/middlewares/auth.middleware.ts
export function requireRole(...roles: AuthUser['role'][]): RequestHandler
```

### Alternativas discutidas na reunião
- Não houve alternativa explícita a este reuso: Bruno e Larissa afirmaram "não vamos botar nada novo" [09:29] Bruno. Registrar como decisão sem alternativas observáveis.

### Análise de impacto
- Introdução: não implementada. Afeta APP, HTTP-MW, SHARED, WEBHOOKS.

## Questões a responder no ADR
- Onde o `publishWebhookEvent` fica (função no módulo webhooks chamada por `order.service.ts`) e como respeita a fronteira entre módulos.

## ADRs potenciais relacionados
- `outbox-transacional-mysql-na-transacao-de-status.md`
- `politica-retry-backoff-e-dead-letter-com-replay-admin.md`

## Notas adicionais
- Fora de escopo: endurecer autorização do CRUD "mais pra frente" [09:37] Sofia.
