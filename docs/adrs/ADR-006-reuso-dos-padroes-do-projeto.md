# ADR-006: Reuso máximo dos padrões existentes do projeto no módulo de webhooks

- **Status:** Aceito
- **Data:** reunião técnica de quinta-feira, 09:00 (decidido às [09:30])
- **Decisores:** Larissa (Tech Lead), Bruno (Pedidos)
- **Consultados:** Diego (Plataforma), Sofia (Segurança)

## Contexto

O OMS já tem convenções estabelecidas:

- **Módulos por domínio** em `src/modules/<dominio>/`, com `*.controller.ts`, `*.service.ts`, `*.repository.ts`, `*.routes.ts` e `*.schemas.ts` (ex.: `src/modules/orders/`, `src/modules/customers/`), compostos em `buildControllers` (`src/app.ts`) e montados em `/api/v1` por `buildApiRouter` (`src/routes/index.ts`).
- **Erros:** classe base `AppError` (`src/shared/errors/app-error.ts`) com `statusCode` e `errorCode`. Há subclasses HTTP e de domínio em `src/shared/errors/http-errors.ts`, como `InvalidStatusTransitionError` (`INVALID_STATUS_TRANSITION`) e `InsufficientStockError` (`INSUFFICIENT_STOCK`).
- **Error middleware centralizado** (`src/middlewares/error.middleware.ts`), que trata `AppError`, `ZodError` e erros conhecidos do Prisma, e responde no formato `{ error: { code, message, details? } }`.
- **Autenticação e autorização:** `authenticate` e `requireRole(...)` em `src/middlewares/auth.middleware.ts`. Uso real de `requireRole('ADMIN')` em `src/modules/users/user.routes.ts`.
- **Validação** com schemas Zod e o middleware `validate` (`src/middlewares/validate.middleware.ts`).
- **Logger Pino** compartilhado (`src/shared/logger/index.ts`).

O time é pequeno, e uma feature com outbox, worker e segurança já traz bastante coisa nova. Bruno propôs seguir o padrão em vez de criar estruturas próprias ([09:27]–[09:29] Bruno).

## Decisão

O módulo de webhooks **segue as convenções existentes, sem introduzir ferramentas novas** ([09:30] Larissa, [09:29] Bruno):

1. **Estrutura:** `src/modules/webhooks/` (novo, a criar) com controller, service, repository, routes e schemas ([09:27] Bruno). A lógica do worker fica em `src/modules/webhooks/webhook.processor.ts`, e o entry point em `src/worker.ts` (ambos novos) ([09:28] Bruno).
2. **Erros:** novas classes estendem `AppError` ou suas subclasses, sempre com **prefixo `WEBHOOK_`** nos códigos (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`) ([09:28] Bruno, [09:29] Larissa).
3. **Error middleware sem alteração:** como as novas classes herdam de `AppError`, ele as trata automaticamente ([09:29] Bruno).
4. **Logger:** o mesmo Pino, na API e no worker. Nenhuma biblioteca de log nova ([09:29] Bruno).
5. **Autorização:** `authenticate` em todas as rotas. `requireRole('ADMIN')` no replay da DLQ ([09:36] Larissa). O CRUD de configuração aceita qualquer role autenticada, por enquanto ([09:37] Sofia).
6. **Validação:** schemas Zod no padrão do projeto, incluindo a regra de HTTPS ([09:23] Sofia).
7. **Integração com pedidos** por uma função que recebe o client da transação, `publishWebhookEvent(tx, order, fromStatus, toStatus)`, em vez de injetar um repository inteiro no `OrderService` ([09:41] Bruno, [09:41] Diego).

## Alternativas consideradas

### A1. Estrutura e infraestrutura próprias para o módulo, descartada

Exemplos: um tratamento de erro paralelo ou uma biblioteca nova de logs ou observabilidade.

- **Prós:** liberdade para otimizar o módulo e o worker.
- **Contras:**
  - Mais coisa para aprender e manter.
  - Respostas de erro fora do formato atual.
  - Contraria o "não vamos botar nada novo" ([09:29] Bruno).

### A2. Injetar um `WebhookRepository` no construtor do `OrderService`, descartada

- **Prós:** injeção de dependência explícita, no padrão das classes atuais.
- **Contras:**
  - Acopla `OrderService` a todo o módulo de webhooks.
  - Uma função recebendo `tx` é suficiente e mais simples ([09:41] Diego).

## Consequências

### Positivas

- Curva de aprendizado mínima e revisão de código mais fácil.
- Respostas de erro consistentes em toda a API, sem mexer no error middleware.
- O acoplamento com `orders` fica restrito a uma chamada de função dentro da transação.

### Negativas

- O projeto não tem métricas nem tracing distribuído, e esta decisão não os introduz. A observabilidade do worker fica limitada a logs estruturados e identificadores de correlação.
- `NotFoundError` tem o código fixo `NOT_FOUND`, então `WEBHOOK_NOT_FOUND` exige uma subclasse própria de `AppError` dentro do módulo.
- O logger atual não mascara campos de secret. O módulo precisa garantir que a secret nunca seja logada ([ADR-004](ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)).

### Trade-off

Abre-se mão de ferramentas especializadas, principalmente de observabilidade, em troca de consistência, menor custo de manutenção e entrega dentro das 3 sprints estimadas ([09:46] Larissa).

## Referências

- Transcrição: [09:27]–[09:30], [09:36]–[09:37], [09:41]
- Código: `src/app.ts`, `src/routes/index.ts`, `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/auth.middleware.ts`, `src/modules/users/user.routes.ts`, `src/shared/logger/index.ts`, `src/modules/orders/order.service.ts`
- Relacionados: [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-004](ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)
