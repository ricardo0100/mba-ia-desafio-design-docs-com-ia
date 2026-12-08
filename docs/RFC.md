# RFC: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Autor** | Ricardo Gehrke Filho |
| **Status** | Em revisão |
| **Data** | 2026-12-07 |
| **Revisores** | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. de Segurança) |
| **Origem** | Reunião técnica de quinta-feira, 09:00 ([`TRANSCRICAO.md`](../TRANSCRICAO.md)) |
| **Documentos relacionados** | [PRD](PRD.md) · [FDD](FDD.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md) |

> Citações no formato `[hh:mm] Nome` remetem à transcrição da reunião. Este RFC trata de arquitetura e decisão; o detalhamento de implementação (endpoints, payloads, erros, tabelas, métricas) está no [FDD](FDD.md).

## 1. Resumo (TL;DR)

Propomos notificar clientes B2B por **webhooks de saída** sempre que o status de um pedido mudar. O evento é gravado numa **tabela outbox no MySQL existente, dentro da mesma transação** que muda o status. Um **worker em processo separado** lê a outbox **a cada 2 segundos** e entrega via HTTP **assinado com HMAC-SHA256** e uma secret por endpoint. Falhas são retentadas com **backoff de 1m/5m/30m/2h/12h**; depois disso o evento vai para uma **DLQ** com replay manual por ADMIN. A garantia é **at-least-once**, com `X-Event-Id` para o cliente deduplicar. Nada de infraestrutura nova: o módulo reaproveita os padrões do projeto. A proposta consolida o que foi decidido na reunião `[09:48] Larissa` e abre para revisão os pontos que ficaram sem definição.

## 2. Contexto e problema

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser notificados quando o status de seus pedidos muda. Hoje eles consultam `GET /orders` periodicamente, o que deixa a integração lenta e cara; a Atlas sinalizou que pode migrar para um concorrente se a entrega atrasar `[09:00] Marcos`. Para esses clientes, "tempo real" é **qualquer coisa abaixo de 10 segundos** `[09:02] Marcos`. O fluxo é só de saída: a plataforma envia, os clientes recebem `[09:02] Marcos`.

O OMS atual não tem nenhum mecanismo de evento, fila ou notificação externa. A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), numa transação Prisma que valida a transição pela máquina de estados, debita ou repõe estoque, atualiza `orders` e grava `order_status_history`. Essa transação já é pesada `[09:04] Bruno`, e é nela que o evento precisa nascer para não haver mudança de status sem notificação `[09:40] Bruno`.

## 3. Proposta técnica

### 3.1 Visão geral

```mermaid
flowchart LR
    A[PATCH /orders/:id/status] --> B["OrderService.changeStatus<br/>(transação existente)"]
    B -->|mesma transação| C[(webhook_outbox)]
    W["Worker<br/>processo separado<br/>polling 2s"] -->|lê pendentes| C
    W -->|HTTP POST assinado<br/>timeout 10s| CL[Endpoint do cliente]
    W -->|falha: backoff<br/>1m/5m/30m/2h/12h| C
    W -->|esgotou as tentativas| D[(webhook_dead_letter)]
    ADM[ADMIN] -->|replay manual| D
    D -->|volta como pendente| C
```

### 3.2 Componentes

| Componente | Papel | Decisão |
| --- | --- | --- |
| **Publicação do evento** | `changeStatus` chama uma função que recebe o `tx` da transação e grava o evento na outbox. Só grava se algum webhook do customer quiser aquele status, e grava o payload já renderizado (snapshot) `[09:41] Bruno`, `[09:34] Bruno`, `[09:52] Larissa` | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| **Worker** | Novo entry-point (`src/worker.ts`, novo) com `PrismaClient` próprio, mesmo banco. Polling de 2s, uma única instância, processamento em ordem de criação `[09:09] Diego`, `[09:11] Larissa`, `[09:30] Bruno` | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| **Retry e DLQ** | Backoff 1m/5m/30m/2h/12h; esgotado, o evento vai para uma tabela de dead letter; replay manual via endpoint restrito a ADMIN, com log de auditoria `[09:17] Larissa`, `[09:18] Diego`, `[09:36] Sofia` | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| **Garantia de entrega** | At-least-once; cada evento leva um UUID em `X-Event-Id` para deduplicação no cliente `[09:26] Larissa` | [ADR-004](adrs/ADR-004-entrega-at-least-once-com-x-event-id.md) |
| **Autenticidade** | HMAC-SHA256 do corpo, secret única por endpoint gerada pela plataforma, rotação com 24h de convivência entre secret antiga e nova `[09:22] Sofia` | [ADR-005](adrs/ADR-005-autenticacao-hmac-sha256-por-endpoint.md) |
| **Contrato HTTP** | Payload JSON enxuto (sem itens), headers de identificação e assinatura, timeout de 10s `[09:43] Diego`, `[09:44] Diego`, `[09:42] Diego` | [ADR-006](adrs/ADR-006-contrato-http-do-webhook.md) |
| **Módulo e padrões** | `src/modules/webhooks/` (novo) no mesmo formato dos demais módulos; reuso de `AppError` com códigos `WEBHOOK_*`, Pino, error middleware, Zod e `requireRole` `[09:30] Larissa` | [ADR-007](adrs/ADR-007-reuso-dos-padroes-do-projeto.md) |

### 3.3 Superfície exposta aos clientes

A API ganha o cadastro e a gestão de webhooks por customer (criar, listar, editar e remover, com filtro dos status de interesse), a rotação de secret, a consulta ao histórico de entregas e o replay administrativo da DLQ `[09:31] Marcos`, `[09:33] Bruno`, `[09:34] Marcos`, `[09:35] Diego`. O CRUD aceita qualquer usuário autenticado por enquanto; o replay exige ADMIN `[09:36] Larissa`, `[09:37] Sofia`. O `customer_id` vem no body ou no path, não do JWT, porque o JWT é do usuário operador `[09:32] Larissa`. Os contratos de cada endpoint estão no [FDD](FDD.md).

## 4. Alternativas consideradas

| # | Alternativa | Por que foi descartada |
| --- | --- | --- |
| ALT-01 | **Disparo HTTP síncrono dentro de `changeStatus`** | Um cliente lento travaria mudanças de status de outros pedidos, e uma falha do cliente forçaria rollback de uma mudança legítima `[09:04] Bruno`; "síncrono está fora de questão" `[09:06] Diego`. |
| ALT-02 | **Redis Streams (ou outro broker)** | Exigiria subir e operar nova infraestrutura; para um time pequeno, é overengineering frente à outbox no MySQL que já existe `[09:07] Larissa`, `[09:07] Diego`. |
| ALT-03 | **Trigger de banco para acordar o worker** | O MySQL não tem LISTEN/NOTIFY; o trigger só executa SQL e não avisa um processo externo, o que levaria a improvisos. O polling de 2s já atende o requisito de menos de 10s `[09:09] Diego`. |
| ALT-04 | **Worker dentro do processo da API** | Se a API reinicia, o worker morre junto `[09:11] Diego`. |
| ALT-05 | **3 tentativas** ou **retry indefinido** | 3 esgotariam em cerca de 30 minutos, menos que manutenções de 2h já vistas `[09:16] Diego`; indefinido deixaria eventos pendurados para sempre `[09:15] Diego`. |
| ALT-06 | **Exactly-once** | Exigiria coordenação entre as duas pontas e muito mais complexidade; at-least-once com ID de evento é o padrão de mercado `[09:25] Diego`. |
| ALT-07 | **Secret global da plataforma** | Se vaza uma, vaza tudo `[09:21] Sofia`. |
| ALT-08 | **Guardar só o `order_id` e renderizar no envio** | O evento poderia refletir um estado posterior do pedido; o snapshot na inserção evita esse caso `[09:52] Larissa`. |

## 5. Questões em aberto

### 5.1 Adiadas pela reunião (fora desta fase)

| # | Questão | Situação |
| --- | --- | --- |
| Q-01 | **Rate limiting de saída por cliente** (ex.: 50 pedidos mudando em um minuto) | "Observar e decidir depois" `[09:38] Diego`, `[09:39] Larissa`. |
| Q-02 | **Aviso por email** quando o webhook do cliente falha repetidamente | Fora desta fase, talvez na próxima, após medir o impacto `[09:37] Larissa`. |
| Q-03 | **Escalar para múltiplos workers** | Exige particionar por `order_id` ou lock pessimista; "problema do futuro" `[09:13] Diego`. |
| Q-04 | **Endurecer a autorização do CRUD de webhooks** | Qualquer role autenticada "por enquanto" `[09:37] Sofia`. |
| Q-05 | **Arquivamento de eventos entregues** | Cerca de 30 dias, fora do escopo desta feature `[09:08] Diego`. |

### 5.2 Não decididas, a resolver nesta revisão

| # | Questão | Por que importa | Onde está registrada |
| --- | --- | --- | --- |
| Q-06 | **Cliente lento bloqueando o worker.** Com um único worker e timeout de 10s `[09:42] Diego`, chamadas feitas uma de cada vez deixam um cliente lento atrasar os demais; dois eventos lentos num lote já estouram os 10s `[09:02] Marcos`. Enviar em paralelo dentro do worker, mantendo sequenciais os eventos de um mesmo pedido? | Pode quebrar o principal requisito de latência | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| Q-07 | **Ordem por pedido durante retry.** Um evento em backoff pode ser ultrapassado por eventos posteriores do mesmo pedido (o mesmo vale para o replay). Reter os seguintes ou aceitar fora de ordem? | A ordem por `order_id` `[09:13] Larissa` só vale sem falhas | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md), [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| Q-08 | **Contagem de tentativas.** A soma dos 5 intervalos (≈14,6h) bate com "quase 15 horas" `[09:17] Diego`, o que sugere 1 envio + 5 retentativas = 6 chamadas. Confirmar | Define a regra exata do worker | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| Q-09 | **`X-Event-Id` no replay.** O replay recoloca o evento como pendente `[09:18] Diego`; ele mantém o ID original (o cliente deduplica) ou gera um novo? | Afeta a deduplicação no cliente | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md), [ADR-004](adrs/ADR-004-entrega-at-least-once-com-x-event-id.md) |
| Q-10 | **Armazenamento e geração da secret.** Texto claro ou cifrada em repouso? Como a secret antiga expira após 24h? Sofia quer revisar a geração antes do deploy `[09:46] Sofia` | Segurança; o logger hoje não mascara campos `secret` (`src/shared/logger/index.ts`) | [ADR-005](adrs/ADR-005-autenticacao-hmac-sha256-por-endpoint.md) |
| Q-11 | **Histórico de entregas.** O cliente quer ver as últimas 100 entregas com payload, resposta e tempo `[09:34] Marcos`, mas a reunião não definiu onde esse histórico é persistido nem nomeou a tabela de configuração | Modelagem de dados | [FDD](FDD.md) |
| Q-12 | **Versionamento do payload e do `event_type`** | O contrato será público no portal `[09:40] Marcos` | [ADR-006](adrs/ADR-006-contrato-http-do-webhook.md) |

Além dessas, o FDD lista nove pendências de implementação de menor alcance (P-01 a P-09), que também devem passar por esta revisão: tamanho do lote, recuperação de eventos órfãos, codificação da assinatura, evento na criação do pedido, nova rotação dentro das 24h, eventos de endpoint removido, listagem da DLQ, retenção do corpo de resposta e ferramenta de métricas e tracing. Ver [FDD, seção 13](FDD.md#13-pendências-específicas-deste-fdd).

## 6. Impacto e riscos

**Impacto no sistema existente**

- **Transação de mudança de status:** `changeStatus` passa a gravar na outbox (e a consultar os webhooks do customer para filtrar). Se essa gravação falhar, a mudança de status sofre rollback `[09:40] Bruno`; esse é o acoplamento aceito em troca da consistência `[09:41] Diego`.
- **Operação:** um segundo processo (`npm run worker`, novo) para implantar e monitorar, no mesmo banco `[09:11] Larissa`, `[09:11] Diego`. Mais de uma instância quebra a ordem por pedido `[09:12] Diego`.
- **Banco:** novas tabelas via migration Prisma; a outbox cresce até existir arquivamento (Q-05).
- **Contrato externo:** payload e headers passam a ser públicos, documentados por Marcos no portal de desenvolvedor, inclusive a semântica at-least-once `[09:26] Marcos`, `[09:40] Marcos`.

**Riscos**

| Risco | Mitigação proposta |
| --- | --- |
| Cliente lento degrada a latência de todos (Q-06) | Decidir a estratégia de envio nesta revisão; medir a duração dos lotes (ver Observabilidade no FDD) |
| Cliente não deduplica e processa o evento duas vezes `[09:25] Sofia` | `X-Event-Id` em todo envio; destaque no portal `[09:26] Marcos` |
| Vazamento de secret, já ocorrido com um cliente `[09:22] Diego` | Secret por endpoint, rotação com 24h de convivência `[09:21] Sofia`; não logar a secret (Q-10) |
| Prazo: a Atlas quer a entrega até o fim de novembro `[09:45] Marcos` | Estimativa de três sprints com a revisão de segurança incluída `[09:46] Larissa`, `[09:47] Larissa`; pelo menos dois dias úteis para Sofia revisar HMAC e geração de secret antes do deploy `[09:46] Sofia` |

## 7. Decisões relacionadas

| ADR | Decisão |
| --- | --- |
| [ADR-001](adrs/ADR-001-outbox-no-mysql.md) | Outbox transacional no MySQL dentro da transação de mudança de status |
| [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) | Worker em processo separado com polling de 2s (single-worker, ordem por `order_id`) |
| [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) | Retry com backoff 1m/5m/30m/2h/12h, DLQ em tabela separada e replay ADMIN |
| [ADR-004](adrs/ADR-004-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com deduplicação via `X-Event-Id` |
| [ADR-005](adrs/ADR-005-autenticacao-hmac-sha256-por-endpoint.md) | HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h |
| [ADR-006](adrs/ADR-006-contrato-http-do-webhook.md) | Contrato HTTP: payload enxuto, headers e timeout de 10s |
| [ADR-007](adrs/ADR-007-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões existentes do projeto |
