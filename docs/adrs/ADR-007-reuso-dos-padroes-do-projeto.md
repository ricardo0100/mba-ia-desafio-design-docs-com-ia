# ADR-007: Reuso dos padrões do projeto no módulo webhooks

**Data da decisão:** reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data de calendário)  
**Decisores:** Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. Segurança)  
**ADRs relacionados:**

- Relacionado a: [ADR-001](ADR-001-outbox-no-mysql.md) — Outbox transacional no MySQL dentro da transação de mudança de status
- Relacionado a: [ADR-002](ADR-002-worker-separado-em-polling.md) — Worker em processo separado com polling de 2s e ordenação por order_id (single-worker)

> **Nota:** o módulo WEBHOOKS é **planejado** e ainda não existe no código. Afirmações sobre a reunião citam `[hh:mm] Nome` de [`TRANSCRICAO.md`](../../TRANSCRICAO.md); caminhos de arquivo citados existem no repositório, salvo quando marcados como "(planejado)".

## Status

Aceito. Decidido na reunião técnica: "Decisão: reuso máximo do que já existe" [09:30] Larissa, confirmado no resumo final [09:48] Larissa, sem objeções [09:49] Diego, [09:49] Bruno.

## Contexto

Três clientes B2B pediram notificação quase em tempo real da mudança de status dos pedidos [09:00] Marcos. A reunião definiu uma nova funcionalidade de webhooks de saída [09:03] Sofia. Ao tratar da estrutura de código, Bruno observou que "a gente tem um padrão claro na codebase": cada domínio é um módulo em `src/modules` com controller, service, repository, routes e schemas [09:27] Bruno.

O repositório já tem módulos `auth`, `customers`, `orders`, `products` e `users` em `src/modules`. O módulo `src/modules/orders` (`order.controller.ts`, `order.service.ts`, `order.repository.ts`, `order.routes.ts`, `order.schemas.ts`) é o modelo em camadas. Erros usam `AppError` (`src/shared/errors/app-error.ts`) e subclasses em `src/shared/errors/http-errors.ts`, com códigos estáveis como `INSUFFICIENT_STOCK` e `INVALID_STATUS_TRANSITION` [09:28] Bruno. O logger Pino está em `src/shared/logger/index.ts`, e o tratamento central de erros em `src/middlewares/error.middleware.ts`, que já cobre AppError, Zod e Prisma [09:29] Bruno.

A decisão a registrar é se o módulo de webhooks segue essas convenções ou introduz estrutura, biblioteca ou mecanismo próprios.

## Decisão

Reuso máximo do que já existe: `AppError`, Pino, error middleware, padrão de módulos, padrão de schemas Zod e padrão de códigos de erro. O webhook "fica como módulo igual aos outros" [09:30] Larissa. Em detalhe:

- **Estrutura:** pasta `src/modules/webhooks` (nova) com controller, service, repository, routes e schemas [09:27] Bruno. A lógica de processamento do worker fica em um arquivo do módulo (por exemplo `webhook.worker.ts` ou `webhook.processor.ts`), com `src/worker.ts` (novo) como entry-point separada [09:28] Bruno. O módulo é registrado na composição existente: `buildControllers` em `src/app.ts` e `buildApiRouter` em `src/routes/index.ts` (inferência a partir do código; a reunião não citou esses arquivos).
- **Erros:** subclasses de `AppError` com prefixo `WEBHOOK_` em todos os códigos, como `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` [09:28] Bruno, [09:29] Larissa. O `error.middleware.ts` "vai pegar nossos erros sem precisar mudar nada" [09:29] Bruno.
- **Logging:** Pino do projeto (`src/shared/logger/index.ts`), "não vamos botar nada novo" [09:29] Bruno. Sofia exigiu que o replay registre quem o executou, para auditoria [09:36] Sofia.
- **Validação:** schemas Zod no padrão existente, aplicados por `src/middlewares/validate.middleware.ts`. A exigência de URL https é "só uma validação no schema Zod" [09:23] Sofia.
- **Autenticação e autorização:** o CRUD de configuração é "endpoint autenticado normal" [09:32] Larissa, aceito para qualquer role autenticada "por enquanto" [09:37] Sofia. O replay da DLQ exige role ADMIN reaproveitando `requireRole` de `src/middlewares/auth.middleware.ts` [09:36] Larissa. O `customer_id` vem no body ou no path, e não do JWT [09:32] Larissa. O JWT atual é do usuário operador, não do cliente [09:32] Bruno.
- **Banco:** o worker, por ser outro processo Node, usa instância própria de `PrismaClient` com a mesma `DATABASE_URL` [09:30] Bruno. Isso é análogo ao cliente criado em `src/config/database.ts`, que é por processo.
- **Identificadores:** UUID, "segue o padrão do resto do projeto" [09:51] Larissa.
- **Integração com ORDERS:** a alteração crítica é no método `changeStatus` de `src/modules/orders/order.service.ts` [09:40] Bruno. Bruno propôs a função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o cliente de transação atual [09:41] Bruno. Diego concordou com "função pura recebendo o tx. Não precisa injetar repository inteiro" [09:41] Diego. O mecanismo transacional é tratado em outro ADR.

## Alternativas Consideradas

A reunião não discutiu alternativa explícita: "não vamos botar nada novo" [09:29] Bruno. As opções 2 e 3 abaixo são plausíveis, não discutidas na reunião, e foram incluídas apenas para dar contraste à decisão.

1. **Reusar os padrões existentes (escolhida).** Módulo em camadas, `AppError`, Pino, error middleware, Zod, `requireRole`.
2. **Estrutura e tratamento de erros próprios do módulo (plausível, não discutida na reunião).** Por exemplo, hierarquia de erros e mapeamento HTTP específicos de webhooks, e um módulo mais enxuto, sem repository.
3. **Biblioteca ou serviço novo para entrega (plausível, não discutida na reunião).** Por exemplo, framework de jobs ou de logging dedicado ao worker. A reunião rejeitou infraestrutura adicional ao tratar do outbox [09:07] Diego, mas não discutiu bibliotecas de aplicação.

## Prós e Contras das Alternativas

### Opção 1: Reusar padrões existentes
- Bom: consistência com os módulos existentes e custo zero de nova tecnologia [09:29] Bruno.
- Bom: o error middleware e o logger funcionam sem alteração [09:29] Bruno.
- Bom: quem conhece `orders` consegue navegar em `webhooks`.
- Ruim: herda as limitações atuais. `requireRole` hoje tem um único uso (`src/modules/users/user.routes.ts`).

### Opção 2: Estrutura própria (plausível, não discutida na reunião)
- Bom: poderia ajustar a estrutura ao worker, que não é uma rota HTTP.
- Ruim: duas convenções convivendo no mesmo código.
- Ruim: exige adaptar o error middleware a um segundo formato de erro.

### Opção 3: Biblioteca nova (plausível, não discutida na reunião)
- Bom: poderia trazer recursos prontos de execução de jobs.
- Ruim: nova dependência para um time pequeno [09:07] Diego, com custo de aprendizado e operação.
- Ruim: duplica o que o Pino e o error middleware já fazem.

## Consequências

### Positivas
- Menor curva para implementar e revisar: o módulo segue convenções já conhecidas pelo time.
- Erros de webhook seguem o mesmo contrato HTTP dos demais módulos, com o prefixo `WEBHOOK_` separando o domínio [09:29] Larissa.
- Nenhuma mudança no error middleware, no logger ou na configuração do Prisma.

### Negativas
- O módulo herda as limitações dos padrões atuais. A reunião adiou o endurecimento da autorização do CRUD ("mais pra frente a gente pode endurecer") [09:37] Sofia.
- `order.service.ts` passa a depender de uma função do módulo webhooks, acoplando ORDERS a WEBHOOKS na transação de `changeStatus` [09:40] Bruno.
- O worker é um segundo processo com seu próprio `PrismaClient` [09:30] Bruno, então o reuso de `src/config/database.ts` é conceitual, não literal.

**Trade-off:** troca-se a liberdade de desenhar uma estrutura sob medida para webhooks por consistência, menor custo e nenhuma tecnologia nova. Em troca, o módulo herda os limites do padrão atual e cria uma dependência entre ORDERS e WEBHOOKS.

## Referências

- `docs/context/TRANSCRICAO.md` ([09:27] a [09:30], [09:36], [09:40] a [09:41])
- `src/modules/orders/order.service.ts` (método `changeStatus`, linha 126)
- `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts`
- `src/middlewares/auth.middleware.ts` (`requireRole`, linha 49)
- `src/app.ts` e `src/routes/index.ts` (composição de controllers e rotas)
