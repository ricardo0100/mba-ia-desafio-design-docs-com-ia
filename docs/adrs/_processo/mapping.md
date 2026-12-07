# Mapeamento de Arquitetura da Base de Código

## Visão Geral do Projeto

- **Nome**: `order-management-api` (OMS - Order Management System)
- **Propósito**: API REST para gestão de pedidos, clientes, produtos e usuários, com controle de estoque e histórico de status de pedidos.
- **Tipo**: Monólito modular, API HTTP (backend apenas, sem frontend).
- **Linguagem**: TypeScript 5.6 (ES2022, ESM, `moduleResolution: Bundler`, `strict` + `noUncheckedIndexedAccess`).
- **Runtime**: Node.js >= 20.
- **Framework**: Express 4.21.
- **Escopo analisado**: `src/`, `prisma/`, `tests/` e arquivos de raiz de build/infra (`package.json`, `docker-compose.yml`, `tsconfig*.json`, `vitest.config.ts`). Ignorados: `docs-old/`, `notas/`, `.claude/`.
- **Tamanho**: ~1.700 linhas em `src/`, 43 arquivos TypeScript/SQL/Prisma no escopo; 17 commits no histórico git.

## Stack Tecnológica

| Camada | Tecnologia | Versão |
|---|---|---|
| Linguagem | TypeScript | 5.6.3 |
| Runtime | Node.js | >= 20 |
| Framework HTTP | Express | 4.21.1 |
| ORM / acesso a dados | Prisma Client | 5.22.0 |
| Banco de dados | MySQL | 8.0 (docker-compose) |
| Migrações | Prisma Migrate (`prisma/migrations`, shadow DB) | 5.22.0 |
| Validação | Zod | 3.23.8 |
| Autenticação | JWT (`jsonwebtoken` 9.0.2) + bcrypt 5.1.1 (10 rounds) | - |
| Logging | pino 9.5 + pino-http 10.3 (dependência declarada) + pino-pretty (dev) | - |
| IDs | UUID v4 (`uuid` 11.0.3; `@default(uuid())` no Prisma) | - |
| Testes | Vitest 2.1.4 + Supertest 7.0.0 | - |
| Qualidade | ESLint 8 + @typescript-eslint, Prettier 3 | - |
| Execução dev | tsx (watch, `--env-file`) | 4.19.2 |
| Infra local | Docker Compose (serviço único MySQL com healthcheck e volume) | - |

Não foram encontrados: message broker, cache (Redis), filas, cloud IaC, Dockerfile da aplicação, pipeline de CI, OpenAPI/Swagger, rate limiting, CORS/helmet.

## Notas de Contexto

**Arquivos de contexto analisados**: `docs/context/TRANSCRICAO.md` (transcrição literal de reunião técnica, quinta-feira 09:00, ~55 min, call remota; participantes: Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, time de Pedidos), Diego (Eng. Sênior, time de Plataforma), Sofia (Eng. de Segurança)).

**Natureza do contexto**: a transcrição trata de uma funcionalidade NOVA, **ainda não implementada**: o *Sistema de Webhooks de Notificação de Pedidos*. Nada do que está descrito abaixo existe hoje no código (verificado: não há `src/modules/webhooks`, `src/worker.ts`, script `npm run worker`, nem tabelas `webhook_*` em `prisma/schema.prisma`). Tudo é tratado como **planejado**. Citações no formato `[hh:mm] Pessoa` referem-se à transcrição.

**Observação do código (independente do contexto)**: `pino-http` consta em `package.json`, mas o logging HTTP é feito por middleware próprio (`request-logger.middleware.ts`), o que sugere dependência não utilizada.

### Motivação e requisitos de negócio

- Três clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) pedem notificação quando o status de seus pedidos muda; hoje fazem polling em `GET /orders` [09:00] Marcos. A Atlas indica risco de migrar para concorrente se não entregar até o fim do trimestre [09:00] Marcos; prazo citado: fim de novembro [09:45] Marcos.
- "Tempo real" para os clientes = abaixo de 10 segundos [09:02] Marcos.
- Escopo: apenas webhooks de saída (outbound), da plataforma para o cliente [09:02] Marcos, [09:03] Sofia.

### Decisões tomadas (planejadas, não implementadas)

| Tema | Decisão | Fonte |
|---|---|---|
| Disparo | Não síncrono no service de orders: a transação de status já é pesada e um cliente lento/fora do ar travaria mudanças de status | [09:04] Bruno, [09:04] Larissa, [09:06] Diego |
| Padrão | Transactional Outbox no MySQL existente, não Redis Streams/fila (evitar nova infra, time pequeno) | [09:06] Diego, [09:07] Larissa, [09:07] Diego, [09:08] Larissa |
| Atomicidade | Evento inserido em `webhook_outbox` na mesma transação que atualiza `orders` e `order_status_history`; falha na outbox causa rollback | [09:06] Diego, [09:40] Bruno, [09:41] Diego |
| Índices da outbox | Índice em status (pendente, processando, falhou, entregue) e em `created_at`; arquivamento de linhas entregues (~30 dias) fora do escopo | [09:08] Diego |
| Leitura | Worker em polling a cada 2 s, lotes pequenos de pendentes; latência de até 2 s aceita (MySQL sem LISTEN/NOTIFY) | [09:09] Diego, [09:10] Larissa |
| Processo | Worker em processo separado da API, mesmo banco/stack, `PrismaClient` próprio (mesma `DATABASE_URL`) | [09:11] Diego, [09:11] Larissa, [09:11] Bruno, [09:30] Bruno |
| Entry-point | Novo `src/worker.ts` e script `npm run worker`; lógica em `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts` | [09:11] Larissa, [09:28] Bruno |
| Ordenação | Worker único, ordem por `created_at` da outbox; garantia apenas por `order_id` e enquanto single-worker (limitação conhecida; escala futura via partição por `order_id` ou lock pessimista) | [09:12] Diego, [09:13] Diego, [09:13] Larissa |
| Retry | Backoff exponencial, 5 tentativas, 1m/5m/30m/2h/12h; retry indefinido e 3 tentativas foram rejeitados | [09:15] Diego, [09:16] Diego, [09:17] Larissa |
| DLQ | Tabela separada `webhook_dead_letter` (payload, motivo da falha, timestamp) | [09:18] Diego |
| Replay | `POST /admin/webhooks/dead-letter/:id/replay` recoloca na outbox como pendente; exige role ADMIN, reaproveitando `requireRole`, e registra em log quem executou (auditoria) | [09:18] Diego, [09:35] Diego, [09:36] Sofia, [09:36] Larissa |
| Assinatura | HMAC-SHA256 sobre o corpo, header `X-Signature` | [09:20] Sofia, [09:22] Sofia |
| Secrets | Secret única por endpoint; gerada pela plataforma e devolvida na criação; rotacionável via API com grace period de 24 h para a antiga | [09:21] Sofia, [09:31] Marcos, [09:22] Sofia |
| Semântica de entrega | At-least-once; dedup do lado do cliente via `X-Event-Id` (UUID gerado ao entrar na outbox); exactly-once rejeitado por complexidade | [09:24] Diego, [09:25] Diego, [09:26] Larissa |
| Timeout HTTP | 10 s; excedido = falha e retry | [09:42] Diego |
| Payload | JSON: `event_id`, `event_type` (`order.status_changed`), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, campos básicos como `total_cents`; sem itens (cliente consulta `GET /orders/:id`) | [09:43] Diego |
| Headers | `X-Event-Id`, `X-Signature`, `X-Timestamp` (detecção de replay), `Content-Type: application/json`, `X-Webhook-Id` | [09:44] Diego, [09:44] Sofia, [09:45] Diego |
| Snapshot | Payload já renderizado na inserção da outbox (estado no momento da mudança) | [09:52] Larissa, [09:52] Diego, [09:52] Bruno |
| Filtro de eventos | Cada webhook escolhe quais status ouvir; filtro aplicado na inserção na outbox (sem webhook interessado, nada é inserido) | [09:33] Bruno, [09:33] Marcos, [09:34] Bruno, [09:34] Diego |
| IDs | UUID para as novas tabelas, seguindo o padrão do projeto | [09:51] Larissa |
| Reuso de padrões | Módulo `src/modules/webhooks` (controller, service, repository, routes, schemas), `AppError` e subclasses, códigos de erro com prefixo `WEBHOOK_` (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`), Pino, error middleware central, schemas Zod | [09:27] Bruno, [09:28] Bruno, [09:29] Larissa, [09:29] Bruno, [09:30] Larissa |
| Autorização | CRUD de configuração: qualquer role autenticada (a endurecer depois); `customer_id` informado em body/path, não vem do JWT, pois o JWT é de usuário operador | [09:36] Marcos, [09:37] Sofia, [09:32] Bruno, [09:32] Larissa |
| Endpoints de configuração | POST (cria), PATCH (edita), DELETE (remove), GET (lista por customer), `GET /webhooks/:id/deliveries` (histórico: sucesso/falha, payload, response, tempo; "últimos 100") | [09:31] Marcos, [09:33] Bruno, [09:34] Marcos |
| Prazo | Três sprints, incluindo revisão de segurança da Sofia (mínimo 2 dias úteis antes do deploy) | [09:46] Larissa, [09:46] Sofia, [09:47] Larissa |

Itens tratados na reunião como requisitos não funcionais ou validações, não como decisões arquiteturais: URL do webhook obrigatoriamente `https` (validação no schema Zod) [09:23] Sofia; limite de payload de 64 KB com erro (sem truncar) se excedido [09:23] Sofia, [09:24] Diego, [09:24] Larissa.

### Descartado ou adiado

- Disparo síncrono dentro do service de orders: descartado [09:04] Bruno, [09:06] Diego.
- Redis Streams / fila externa / Redis Cluster: descartado como overengineering [09:07] Larissa, [09:07] Diego.
- Trigger de banco para notificar o worker: descartado (não notifica processo externo) [09:09] Diego.
- 3 tentativas de retry: rejeitado (curto demais) [09:16] Diego; retry indefinido: rejeitado (evento pendurado) [09:15] Diego.
- Exactly-once: descartado [09:25] Diego.
- Notificação por email ao cliente quando o webhook falha: fora de escopo, talvez próxima fase [09:37] Larissa, [09:38] Marcos.
- Rate limiting de saída por cliente: não incluído; "observar e decidir depois" (ponto em aberto) [09:38] Diego, [09:39] Larissa.
- Dashboard visual para o cliente: fora de escopo; projeto separado do time de frontend [09:40] Larissa.
- Múltiplos workers / ordenação global: limitação conhecida, "problema do futuro" [09:13] Diego, [09:13] Larissa.
- Arquivamento de linhas entregues da outbox: fora do escopo desta feature [09:08] Diego.
- Endurecimento de autorização do CRUD de webhooks: "mais pra frente" [09:37] Sofia.

### Discrepâncias e pontos de atenção entre contexto e código

- A transcrição cita colunas/tabelas em snake_case (`order_status_history`, `stock_quantity`) [09:04] Bruno. No código, `order_status_history` existe (`@@map` em `prisma/schema.prisma`), e o estoque é o campo Prisma `stockQuantity` em `Product`.
- `[09:32] Bruno` afirma que o JWT é do usuário operador. Confere com `src/middlewares/auth.middleware.ts` (payload `sub/email/role`, sem `customerId`); por isso o `customer_id` virá no body/path.
- `[09:41] Bruno` propõe `publishWebhookEvent(tx, order, fromStatus, toStatus)`; `OrderService.changeStatus` já usa `tx` interativo do Prisma, mas hoje o service recebe `prisma` diretamente (`src/app.ts`), então a função recebendo `tx` é compatível com o padrão atual.
- `requireRole` hoje é usado somente em `GET /users/:id` (`src/modules/users/user.routes.ts`); o replay de DLQ seria o segundo uso.
- A transcrição não define o formato exato do corpo dos endpoints, nomes finais de tabelas de configuração/entregas (apenas "tabela de configuração de webhook" [09:21] Bruno) nem a origem do histórico de entregas; ficam em aberto.

## Módulos do Sistema

### Índice de Módulos

1. **APP** - Composição e Bootstrap: montagem do app Express, injeção manual de dependências, startup/shutdown.
2. **CONFIG** - Configuração e Infra de Conexão: variáveis de ambiente validadas e cliente Prisma.
3. **HTTP-MW** - Middlewares HTTP: autenticação/autorização, validação, logging de requisição, tratamento de erros.
4. **SHARED** - Núcleo Compartilhado: hierarquia de erros, logger, paginação.
5. **AUTH** - Autenticação: registro, login e emissão de JWT.
6. **USERS** - Usuários: persistência e consulta de usuários (RBAC ADMIN/OPERATOR).
7. **CUSTOMERS** - Clientes: CRUD de clientes.
8. **PRODUCTS** - Produtos: CRUD de produtos e estoque base.
9. **ORDERS** - Pedidos: criação transacional, máquina de estados, estoque, histórico, numeração sequencial.
10. **DATA** - Camada de Dados: schema Prisma, migrações, seed, MySQL.
11. **TEST** - Testes de Integração: Vitest + Supertest contra banco real.
12. **INFRA** - Infraestrutura e Build: docker-compose, tsconfig, scripts npm.
13. **WEBHOOKS** - [PLANEJADO, NÃO EXISTE NO CÓDIGO] Webhooks de Notificação de Pedidos: outbox transacional, worker separado, retry/DLQ, assinatura HMAC (fonte: `docs/context/TRANSCRICAO.md`).

---

### APP: Composição e Bootstrap
**Propósito**: Construir a aplicação Express, compor dependências e gerenciar ciclo de vida do processo.
**Localização**: `src/app.ts`, `src/server.ts`, `src/routes/index.ts`
**Componentes-chave**: `buildApp`, `buildControllers` (composition root manual), `buildApiRouter`, bootstrap com graceful shutdown (SIGINT/SIGTERM), endpoint `/health`, prefixo `/api/v1`, handler 404 via `NotFoundError`.
**Tecnologias**: Express, Prisma.
**Dependências**: internas: todos os módulos de domínio, HTTP-MW, CONFIG; externas: express.
**Padrões**: Application factory (`buildApp({ prisma })`), injeção de dependência por construtor sem container (composition root), router builders por módulo, versionamento de API por path (`/api/v1`).
**Arquivos-chave**: `src/app.ts`, `src/server.ts`, `src/routes/index.ts`
**Escopo**: Pequeno - 3 arquivos

### CONFIG: Configuração e Conexão
**Propósito**: Carregar e validar configuração de ambiente e fornecer o cliente de banco.
**Localização**: `src/config/*`
**Componentes-chave**: `env` (schema Zod, fail-fast com `process.exit(1)`), `prisma` (singleton `PrismaClient` com log por ambiente).
**Tecnologias**: Zod, Prisma Client, `.env` via `--env-file` do Node.
**Dependências**: internas: nenhuma; externas: zod, @prisma/client.
**Padrões**: Configuração tipada e validada na inicialização (12-factor), singleton de módulo.
**Arquivos-chave**: `src/config/env.ts`, `src/config/database.ts`
**Escopo**: Pequeno - 2 arquivos

### HTTP-MW: Middlewares HTTP
**Propósito**: Preocupações transversais da camada HTTP.
**Localização**: `src/middlewares/*`
**Componentes-chave**: `authenticate` (Bearer JWT, popula `req.user`), `requireRole` (RBAC), `validate` (Zod para body/query/params), `requestLogger` (X-Request-Id, duração, userId), `errorMiddleware` (mapeia AppError, ZodError e erros Prisma P2002/P2025 para respostas JSON padronizadas).
**Tecnologias**: Express, jsonwebtoken, Zod, Prisma (tipos de erro), pino, uuid.
**Dependências**: internas: CONFIG, SHARED; externas: jsonwebtoken, zod.
**Padrões**: Middleware chain, validação declarativa por rota, tratamento centralizado de erros com envelope `{ error: { code, message, details } }`, correlação por request-id, augmentation de tipos do Express.
**Arquivos-chave**: `src/middlewares/auth.middleware.ts`, `error.middleware.ts`, `validate.middleware.ts`, `request-logger.middleware.ts`
**Escopo**: Pequeno - 4 arquivos

### SHARED: Núcleo Compartilhado
**Propósito**: Utilitários reutilizados entre módulos.
**Localização**: `src/shared/*`
**Componentes-chave**: `AppError` e subclasses HTTP (`NotFoundError`, `ConflictError`, `UnprocessableEntityError`, `InvalidStatusTransitionError`, `InsufficientStockError`), logger pino com redaction de segredos (authorization, cookie, password, token), helpers de paginação (`paginated`, envelope `{ data, pagination }`).
**Tecnologias**: pino, TypeScript.
**Dependências**: internas: CONFIG; externas: pino.
**Padrões**: Hierarquia de exceções de domínio com código de erro estável, logging estruturado JSON, envelope de paginação offset (page/pageSize).
**Arquivos-chave**: `src/shared/errors/http-errors.ts`, `src/shared/logger/index.ts`, `src/shared/http/response.ts`
**Escopo**: Pequeno - 5 arquivos

### AUTH: Autenticação
**Propósito**: Registro público, login e identificação do usuário corrente.
**Localização**: `src/modules/auth/*`
**Componentes-chave**: `AuthService` (bcrypt.compare, `jwt.sign` com `sub/email/role`), rotas `POST /auth/register`, `POST /auth/login`, `GET /auth/me`.
**Tecnologias**: jsonwebtoken, bcrypt, Zod.
**Dependências**: internas: USERS, CONFIG, SHARED, HTTP-MW; externas: jsonwebtoken, bcrypt.
**Padrões**: JWT stateless (sem refresh token nem revogação), Controller -> Service, mensagem genérica de credenciais inválidas.
**Arquivos-chave**: `auth.service.ts`, `auth.routes.ts`, `auth.schemas.ts`
**Escopo**: Pequeno - 4 arquivos

### USERS: Usuários
**Propósito**: Gestão de usuários e papéis (ADMIN, OPERATOR).
**Localização**: `src/modules/users/*`
**Componentes-chave**: `UserService.createUser` (hash bcrypt, 10 rounds), `toPublic` (omite `passwordHash`), única rota `GET /users/:id` restrita a ADMIN (único uso de `requireRole`).
**Tecnologias**: Prisma, bcrypt, Zod.
**Dependências**: internas: SHARED, HTTP-MW, DATA; externas: bcrypt.
**Padrões**: Controller -> Service -> Repository, DTO público separado da entidade.
**Arquivos-chave**: `user.service.ts`, `user.repository.ts`, `user.routes.ts`
**Escopo**: Pequeno - 5 arquivos

### CUSTOMERS: Clientes
**Propósito**: CRUD de clientes (endereço armazenado como JSON).
**Localização**: `src/modules/customers/*`
**Componentes-chave**: `CustomerController/Service/Repository`, schemas Zod, rotas autenticadas.
**Tecnologias**: Prisma, Zod, Express.
**Dependências**: internas: SHARED, HTTP-MW, DATA.
**Padrões**: Controller -> Service -> Repository, paginação offset.
**Arquivos-chave**: `customer.service.ts`, `customer.repository.ts`, `customer.routes.ts`
**Escopo**: Pequeno - 5 arquivos

### PRODUCTS: Produtos
**Propósito**: CRUD de produtos com SKU único, preço em centavos, estoque e flag `active`.
**Localização**: `src/modules/products/*`
**Componentes-chave**: `ProductService` (unicidade de SKU, busca/filtro), repository, schemas, rotas.
**Tecnologias**: Prisma, Zod, Express.
**Dependências**: internas: SHARED, HTTP-MW, DATA.
**Padrões**: Controller -> Service -> Repository, valores monetários como inteiros em centavos, paginação offset.
**Arquivos-chave**: `product.service.ts`, `product.repository.ts`, `product.routes.ts`
**Escopo**: Pequeno - 5 arquivos

### ORDERS: Pedidos
**Propósito**: Núcleo de negócio: ciclo de vida de pedidos.
**Localização**: `src/modules/orders/*`
**Componentes-chave**:
- `OrderService.create`: transação Prisma interativa (`$transaction`) que valida cliente/produtos, congela preço unitário no item, agrega itens duplicados, calcula subtotal/desconto/total e grava histórico inicial.
- `OrderService.changeStatus`: transição de status transacional com validação por tabela de transições.
- `order.status.ts`: máquina de estados (PENDING -> PAID -> PROCESSING -> SHIPPED -> DELIVERED; CANCELLED a partir de PENDING/PAID/PROCESSING), regras de débito de estoque (PENDING->PAID) e reposição (cancelamento de PAID/PROCESSING).
- `reserveOrderNumber`: numeração `ORD-000001` via tabela `order_number_sequence` com upsert/increment.
- `OrderService.delete`: exclusão restrita a PENDING/CANCELLED.
**Tecnologias**: Prisma (transações), Zod, Express.
**Dependências**: internas: CUSTOMERS, PRODUCTS, USERS (via FK), SHARED, HTTP-MW, DATA.
**Padrões**: Controller -> Service -> Repository, Unit of Work via `prisma.$transaction`, state machine declarativa, trilha de auditoria (`OrderStatusHistory`), snapshot de preço, sequência de numeração em banco, erros de domínio tipados. Observação: o serviço acessa `tx.*` do Prisma diretamente (bypass do repository) e a checagem de estoque (read-then-decrement) não usa lock explícito.
**Arquivos-chave**: `order.service.ts` (255 linhas), `order.status.ts`, `order.repository.ts`, `order.routes.ts`
**Escopo**: Médio - 6 arquivos

### DATA: Camada de Dados
**Propósito**: Modelo relacional, migrações e dados iniciais.
**Localização**: `prisma/*`
**Componentes-chave**: `schema.prisma` (User, Customer, Product, Order, OrderItem, OrderStatusHistory, OrderNumberSequence; enums UserRole e OrderStatus), migração `20260519182739_init`, `seed.ts`.
**Tecnologias**: Prisma 5.22, MySQL 8.0 (utf8mb4_unicode_ci), `shadowDatabaseUrl`.
**Dependências**: externas: MySQL.
**Padrões**: Schema-first com migrações versionadas, PKs UUID `CHAR(36)`, `@@map` para tabelas snake_case, valores monetários em centavos (`Int`), `Json` para endereço, `onDelete: Cascade` em itens e histórico, índices em colunas de filtro, colunas `createdAt/updatedAt` padrão.
**Arquivos-chave**: `prisma/schema.prisma`, `prisma/migrations/20260519182739_init/migration.sql`, `prisma/seed.ts`
**Escopo**: Pequeno - 4 arquivos

### TEST: Testes de Integração
**Propósito**: Verificar a API de ponta a ponta contra MySQL real.
**Localização**: `tests/*`
**Componentes-chave**: `auth.test.ts`, `orders.test.ts`, `setup.ts` (limpeza de tabelas em `beforeEach`), `helpers/factories.ts` (`getTestApp`, criação de usuário/cliente/produto).
**Tecnologias**: Vitest (fork único, sem paralelismo de arquivos), Supertest, Prisma.
**Dependências**: internas: APP, DATA, CONFIG.
**Padrões**: Testes de integração sem mocks, factories de teste, reset de banco por teste. Cobertura apenas de auth e orders.
**Arquivos-chave**: `tests/orders.test.ts`, `tests/helpers/factories.ts`, `tests/setup.ts`
**Escopo**: Pequeno - 4 arquivos

### INFRA: Infraestrutura e Build
**Propósito**: Ambiente local e toolchain.
**Localização**: raiz (`docker-compose.yml`, `package.json`, `tsconfig.json`, `tsconfig.build.json`, `vitest.config.ts`)
**Componentes-chave**: serviço MySQL 8.0 com healthcheck, volume nomeado e charset utf8mb4; scripts `dev/build/start/db:*/test/lint/format`; build com `tsc`; ESM (`"type": "module"`); dependências com versões fixas (pinadas).
**Tecnologias**: Docker Compose, tsc, tsx, npm.
**Dependências**: externas: Docker, MySQL.
**Padrões**: Dependências pinadas, ambiente de dev containerizado apenas para o banco.
**Arquivos-chave**: `docker-compose.yml`, `package.json`, `tsconfig.json`
**Escopo**: Pequeno - 5 arquivos

### WEBHOOKS: Webhooks de Notificação de Pedidos [PLANEJADO - NÃO EXISTE NO CÓDIGO]
**Status**: Funcionalidade decidida em reunião técnica, ainda não implementada. Nenhum arquivo deste módulo existe hoje. Todas as afirmações vêm da transcrição (ver "Notas de Contexto" para a tabela completa de decisões com timestamps); a localização abaixo é a **prevista**.
**Propósito**: Notificar clientes B2B via HTTP (outbound) quando o status de um pedido muda, com entrega at-least-once [09:00] Marcos, [09:02] Marcos, [09:26] Larissa.
**Localização prevista**: `src/modules/webhooks/*` (controller, service, repository, routes, schemas [09:27] Bruno), lógica do worker em `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts` [09:28] Bruno, entry-point `src/worker.ts` + script `npm run worker` [09:11] Larissa.
**Componentes-chave previstos**: tabela `webhook_outbox` [09:06] Diego; tabela `webhook_dead_letter` [09:18] Diego; tabela de configuração de webhook com url, secret, customer_id e estado ativo [09:21] Bruno, [09:21] Sofia; função `publishWebhookEvent(tx, order, fromStatus, toStatus)` [09:41] Bruno; worker com polling de 2 s [09:09] Diego; endpoints CRUD, `GET /webhooks/:id/deliveries` e `POST /admin/webhooks/dead-letter/:id/replay` [09:33] Bruno, [09:34] Marcos, [09:35] Diego; endpoint para rotação de secret [09:21] Sofia.
**Tecnologias previstas**: MySQL (outbox), Prisma, Zod, Pino, HMAC-SHA256 [09:20] Sofia. Sem nova infraestrutura (Redis/broker descartados [09:07] Diego).
**Padrões previstos**: Transactional Outbox, Dead Letter Queue em tabela, backoff exponencial 1m/5m/30m/2h/12h [09:17] Larissa, at-least-once com idempotência por `X-Event-Id`, single-worker com ordenação por `order_id`, snapshot do payload na inserção [09:52] Larissa, filtro por status na inserção [09:34] Bruno.
**Pontos de contato com módulos existentes** (caminhos verificados no repositório):
- **ORDERS**: `src/modules/orders/order.service.ts`, método `changeStatus` (transação `$transaction` que atualiza `orders`, insere em `order_status_history` e debita/repõe estoque): ponto crítico onde a inserção na outbox entra na mesma transação [09:40] Bruno, [09:41] Diego. Rota existente `PATCH` de status em `src/modules/orders/order.routes.ts`; `GET /orders` e `GET /orders/:id` citados como alternativa de consulta pelo cliente [09:00] Marcos, [09:43] Diego.
- **APP**: `src/app.ts` (`buildControllers`, composition root manual) e `src/routes/index.ts` (`buildApiRouter`) receberão o novo controller/router, seguindo o padrão atual de módulos [09:27] Bruno, [09:30] Larissa. `src/server.ts` é o modelo do novo `src/worker.ts` [09:11] Larissa.
- **HTTP-MW**: `requireRole` em `src/middlewares/auth.middleware.ts` (replay ADMIN [09:36] Larissa); `authenticate` para o CRUD [09:32] Larissa; `validate` + Zod para schemas [09:30] Larissa; `src/middlewares/error.middleware.ts` já trata AppError/Zod/Prisma sem alteração [09:29] Bruno.
- **SHARED**: `src/shared/errors/app-error.ts` e `http-errors.ts` (AppError e subclasses, códigos como `INSUFFICIENT_STOCK`, `INVALID_STATUS_TRANSITION`) e `src/shared/logger/index.ts` (Pino) [09:28] Bruno, [09:29] Bruno.
- **CONFIG**: `src/config/database.ts` (singleton `PrismaClient`) e `DATABASE_URL` em `src/config/env.ts`; o worker abrirá uma instância separada com a mesma URL [09:30] Bruno.
- **DATA**: `prisma/schema.prisma` receberá novos modelos (UUID, padrão do projeto [09:51] Larissa) e nova migração em `prisma/migrations/`.
- **CUSTOMERS**: `customer_id` é a chave de associação do webhook e do payload [09:21] Bruno, [09:32] Larissa, [09:43] Diego.
- **INFRA**: `package.json` (novo script `worker`); `docker-compose.yml` sem mudança prevista (reuso do MySQL [09:07] Diego).
- **TEST**: testes de integração ponta a ponta previstos junto da integração no order.service [09:46] Larissa.
**Escopo estimado**: três sprints [09:46] Larissa (não é contagem de arquivos; módulo inexistente).
**Fora de escopo / adiado**: ver subseção "Descartado ou adiado" em Notas de Contexto.

## Preocupações Transversais

- **Arquitetura em camadas por módulo de domínio**: `routes -> controller -> service -> repository -> Prisma`, organizada por feature em `src/modules/<dominio>/` com sufixos de arquivo padronizados (`.routes`, `.controller`, `.service`, `.repository`, `.schemas`).
- **Injeção de dependência manual**: composition root em `buildControllers` (`src/app.ts`).
- **Autenticação e autorização**: JWT Bearer stateless (expiração padrão 8h), RBAC com dois papéis; todas as rotas de domínio exigem `authenticate`, `requireRole` usado somente em `GET /users/:id`. `POST /auth/register` é público e aceita `role` no schema de criação (verificar em fase 2).
- **Validação de entrada**: Zod por rota via middleware `validate`; validação de env também com Zod.
- **Tratamento de erros**: hierarquia `AppError` + middleware central com envelope padronizado e mapeamento de erros Prisma.
- **Observabilidade**: logs estruturados pino com redaction, request-id propagado em `X-Request-Id`; sem métricas nem tracing.
- **Transações e consistência**: `prisma.$transaction` para criação de pedido e mudança de status (estoque + histórico atômicos).
- **API**: REST/JSON, versionada em `/api/v1`, paginação offset, health check `/health`.
- **Dinheiro**: sempre inteiros em centavos.
- **Integrações externas**: nenhuma no código atual (sem gateways de pagamento, filas ou webhooks). Planejado: webhooks de saída para clientes B2B (módulo WEBHOOKS, ainda inexistente).
- **Processos**: hoje há um único processo (API, `src/server.ts`); o planejado `src/worker.ts` introduziria um segundo processo [09:11] Diego.

## Sugestão de Módulos para a Fase 2

Maior densidade de decisões arquiteturais prováveis: **ORDERS**, **DATA**, **APP**, **HTTP-MW**, **AUTH**, **INFRA**. O módulo **WEBHOOKS** é planejado (sem código): suas decisões vêm da transcrição e podem ser tratadas na Fase 2 como decisões planejadas, não como evidência de código. Menor densidade: CONFIG, SHARED, USERS, CUSTOMERS, PRODUCTS, TEST.
