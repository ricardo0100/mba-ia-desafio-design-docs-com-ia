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

Nenhum `--context-dir` foi fornecido; mapeamento baseado somente no código. Observação: `pino-http` consta em `package.json`, mas o logging HTTP é feito por middleware próprio (`request-logger.middleware.ts`), o que sugere dependência não utilizada.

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
- **Integrações externas**: nenhuma (sem gateways de pagamento, filas ou webhooks no código atual).

## Sugestão de Módulos para a Fase 2

Maior densidade de decisões arquiteturais prováveis: **ORDERS**, **DATA**, **APP**, **HTTP-MW**, **AUTH**, **INFRA**. Menor densidade: CONFIG, SHARED, USERS, CUSTOMERS, PRODUCTS, TEST.
