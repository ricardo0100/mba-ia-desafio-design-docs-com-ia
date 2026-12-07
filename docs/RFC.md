# RFC — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Autor** | Ricardo Gehrke Filho |
| **Status** | Em revisão |
| **Data** | Semana da reunião técnica (a transcrição não informa a data) |
| **Revisores** | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. de Segurança) |
| **Origem** | Reunião técnica de quinta-feira, 09:00 (`TRANSCRICAO.md`) |
| **Documentos relacionados** | [PRD](PRD.md) · [FDD](FDD.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md) |

---

## 1. Resumo executivo (TL;DR)

Propomos notificar clientes B2B por **webhooks outbound** sempre que o status de um pedido mudar. A solução tem cinco peças:

1. **Registro do evento:** o evento é gravado numa tabela **outbox no MySQL**, dentro da mesma transação do `changeStatus`.
2. **Envio:** um **worker em processo separado** lê essa tabela a cada 2s e faz as chamadas HTTP.
3. **Falhas:** cada evento tem **5 retentativas com backoff exponencial**. Os que esgotarem as tentativas vão para uma **DLQ** (tabela de eventos que falharam de vez), com replay manual feito por um ADMIN.
4. **Segurança:** cada envio é assinado com **HMAC-SHA256**, usando uma secret própria de cada endpoint, rotacionável.
5. **Garantia de entrega:** **at-least-once**. O cliente pode receber o mesmo evento mais de uma vez e descarta duplicatas pelo header `X-Event-Id`.

O módulo segue os padrões do projeto e não adiciona infraestrutura nova. A estimativa é de **3 sprints**, já incluindo a revisão de segurança.

## 2. Contexto e problema

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser avisados em tempo real quando o status dos pedidos deles mudar ([09:00] Marcos).

- **Situação atual:** eles consultam `GET /orders` periodicamente, o que deixa a integração lenta e cara ([09:00] Marcos).
- **Risco comercial:** a Atlas sinalizou que pode migrar para um concorrente se a solução não sair até o fim do trimestre ([09:00] Marcos).
- **O que é "tempo real" para os clientes:** qualquer coisa abaixo de **10 segundos** ([09:02] Marcos).
- **Direção:** só saída, da plataforma para o cliente ([09:02] Marcos).

O OMS hoje não tem nenhum mecanismo de eventos, filas ou notificação externa. A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`). Esse método roda dentro de uma transação Prisma que atualiza o pedido, grava o histórico e mexe no estoque, e Bruno a descreveu como "já pesada" ([09:04] Bruno).

O desafio é avisar clientes externos, que podem estar lentos ou fora do ar, **sem**:
- comprometer essa transação;
- perder eventos;
- adicionar infraestrutura que um time pequeno não consiga operar ([09:07] Diego).

## 3. Proposta técnica

### 3.1 Visão geral

```
 API (processo atual)                                 Worker (novo processo)
┌──────────────────────────────────┐                ┌──────────────────────────────┐
│ PATCH /orders/:id/status         │                │ polling a cada 2s            │
│  └─ changeStatus  $transaction   │                │  ├─ lê pendentes (lote)      │
│      ├─ UPDATE orders            │                │  ├─ assina (HMAC-SHA256)     │
│      ├─ INSERT status_history    │   MySQL        │  ├─ POST https://cliente     │
│      ├─ estoque                  │  ┌──────────┐  │  │    (timeout 10s)          │
│      └─ publishWebhookEvent(tx) ─┼─►│ outbox   │◄─┤  ├─ sucesso → entregue       │
│                                  │  │ DLQ      │  │  ├─ falha → retry c/ backoff │
│ CRUD /webhooks, deliveries,      │  │ endpoints│  │  └─ esgotou → DLQ            │
│ replay DLQ (ADMIN)               │  └──────────┘  └──────────────────────────────┘
└──────────────────────────────────┘
```

### 3.2 Componentes

| Componente | Responsabilidade | Decisão |
| --- | --- | --- |
| **Outbox transacional** | `changeStatus` chama `publishWebhookEvent(tx, ...)` para gravar o evento na mesma transação. Se a gravação falhar, a mudança de status é desfeita | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| **Snapshot e filtro** | O payload é montado e gravado na inserção, sem os itens do pedido. Só são gravados eventos para webhooks ativos que assinam aquele status. Se nenhum assina, nada é gravado | [ADR-007](adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md) |
| **Worker** | Novo entry point `src/worker.ts` (a criar), rodando em processo separado, com polling a cada 2s, instância única e `PrismaClient` próprio | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| **Resiliência** | Timeout de 10s, 5 retentativas (1m, 5m, 30m, 2h, 12h) e depois DLQ, com replay manual | [ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md) |
| **Segurança** | HMAC-SHA256 sobre o corpo, secret por endpoint gerada pelo sistema, rotação com 24h de transição, só HTTPS | [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) |
| **Garantia de entrega** | At-least-once. O `X-Event-Id` permite ao cliente descartar duplicatas | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| **Padrões do projeto** | Módulo `src/modules/webhooks` (a criar), `AppError` com códigos `WEBHOOK_*`, Pino, error middleware e `requireRole`, sem dependência nova | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |

### 3.3 Superfície pública

Esta seção lista só os recursos. Payloads, códigos de status e erros estão no [FDD](FDD.md).

- **Cadastro de webhooks** (qualquer usuário autenticado):
  - criar, listar por customer, editar e remover ([09:31] Marcos, [09:33] Bruno);
  - rotacionar a secret ([09:21] Sofia);
  - consultar o histórico de entregas ([09:34] Marcos).
- **Administração** (somente `ADMIN`, com registro de quem executou): replay de eventos da DLQ ([09:35] Diego, [09:36] Sofia).
- **Entrega ao cliente:** `POST` JSON com o evento `order.status_changed` e os headers `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id` ([09:43]–[09:45] Diego, Sofia).

### 3.4 Garantias e limites

| Garantia | Limite |
| --- | --- |
| Nenhuma mudança de status sem evento registrado | Vale só para transições via `changeStatus`. A criação do pedido não gera evento nesta fase |
| Primeira entrega em menos de 10s com o cliente disponível | Um evento em retentativa chega com no mínimo 1 minuto de atraso, e pode levar até ~15h |
| Ordem por pedido | Vale só com um worker e em entregas sem falha (ver Q6) |
| Entrega pelo menos uma vez | Pode haver duplicatas, e cabe ao cliente descartá-las |

## 4. Alternativas consideradas

| # | Alternativa | Por que foi descartada (trade-off) | Fonte |
| --- | --- | --- | --- |
| ALT-1 | **Chamada HTTP síncrona dentro do `changeStatus`** | É simples, mas um cliente lento trava a transação e as mudanças de status de outros pedidos. Com o cliente fora do ar, não há saída boa: desfazer a mudança de status não faz sentido | [09:04] Bruno, [09:06] Diego |
| ALT-2 | **Fila externa (Redis Streams / Redis Cluster)** | É uma ferramenta própria para mensageria, mas exige subir e operar infraestrutura nova. Para um time pequeno, é overengineering, e a gravação no banco e a publicação na fila deixam de ser atômicas | [09:07] Larissa, [09:07] Diego |
| ALT-3 | **Trigger de banco / notificação reativa** | Daria menos latência, mas o MySQL não tem `LISTEN/NOTIFY` e um trigger não avisa processo externo. Seria preciso um improviso frágil | [09:09] Bruno, [09:09] Diego |
| ALT-4 | **Worker dentro do processo da API** | Simplificaria o deploy, mas o worker morreria junto em cada reinício da API | [09:11] Diego |
| ALT-5 | **Retry indefinido, ou só 3 tentativas** | Retry indefinido deixa eventos pendurados para sempre. Com 3 tentativas, os eventos se perderiam em ~30 min, menos que uma manutenção comum de 2h | [09:15] Diego, [09:16] Bruno, [09:16] Diego |
| ALT-6 | **Secret global da plataforma** | A gestão seria trivial, mas um vazamento comprometeria todos os clientes | [09:21] Sofia |
| ALT-7 | **Garantia exactly-once** | O cliente não precisaria descartar duplicatas, mas exigiria coordenar os dois lados e seria muito mais complexo | [09:25] Diego |

## 5. Questões em aberto

### 5.1 Deixadas em aberto ou adiadas na reunião

| # | Questão | Situação | Fonte |
| --- | --- | --- | --- |
| Q1 | **Limitar o ritmo de envio por cliente.** Hoje, 50 pedidos mudando de status em um minuto viram 50 chamadas para o cliente | "Observar e decidir depois" | [09:38] Diego, [09:39] Larissa |
| Q2 | **Escalar para vários workers mantendo a ordem por pedido.** As opções citadas foram particionar por `order_id` ou usar lock pessimista | Adiado ("problema do futuro") | [09:13] Bruno, [09:13] Diego |
| Q3 | **Avisar o cliente por e-mail** quando o webhook dele acumular falhas | Próxima fase, depois de medir o impacto | [09:37] Marcos, [09:37] Larissa |
| Q4 | **Arquivar os eventos já entregues** (~30 dias) | Fora do escopo desta feature | [09:08] Diego |
| Q5 | **Restringir quais usuários podem cadastrar webhooks** | "Mais pra frente" | [09:37] Sofia |

### 5.2 Surgidas na elaboração desta proposta (o time precisa confirmar)

| # | Questão | Proposta do autor |
| --- | --- | --- |
| Q6 | **Retentativa e ordem.** Se um evento falha e vai para retentativa, o evento seguinte do mesmo pedido pode chegar antes dele | Aceitar e documentar. O cliente consegue reconciliar pelos campos `from_status`, `to_status` e `timestamp`. Segurar os eventos seguintes poderia travar o pedido por ~15h |
| Q7 | **Um cliente lento atrasa os outros.** Com um worker só e timeout de 10s, envios feitos um a um deixam um endpoint que não responde atrasar todos os outros | Processar o lote em paralelo agrupado por `webhook_id`, com limite de concorrência. Os envios para o mesmo endpoint continuam em sequência |
| Q8 | **Proteção da secret no banco.** Ela precisa ser recuperável para assinar os envios, e a reunião não falou em criptografia | Definir na revisão de segurança da Sofia ([09:46] Sofia) |
| Q9 | **Remoção de webhook: lógica ou física.** A reunião definiu só "DELETE pra remover" ([09:33] Bruno). A remoção física apagaria o histórico de entregas e a evidência da DLQ daquele endpoint | Remoção lógica (`deletedAt`). O endpoint deixa de receber eventos e some das consultas, mas o histórico é preservado |

## 6. Impacto e riscos

### 6.1 Impacto

- **Código existente:**
  - uma chamada a mais dentro da transação de `changeStatus`;
  - registro do novo módulo em `src/app.ts` e `src/routes/index.ts`;
  - novos models em `prisma/schema.prisma`.

  O error middleware e o auth middleware não mudam.
- **Operação:**
  - um novo processo (`npm run worker`) para fazer deploy e monitorar;
  - consultas ao MySQL a cada 2s.
- **Clientes:** precisam validar a assinatura HMAC, descartar duplicatas pelo `X-Event-Id` e lidar com eventos atrasados ou fora de ordem. O Marcos vai documentar isso no portal do desenvolvedor ([09:26] Marcos).
- **Prazo:** 3 sprints, sendo pelo menos 2 dias úteis reservados para a revisão de segurança antes do deploy ([09:46] Larissa, [09:46] Sofia).

### 6.2 Riscos

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| Um endpoint lento atrasa as entregas dos outros clientes (Q7) | Média | Alto | Paralelismo por `webhook_id` com limite de concorrência ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md)) |
| O cliente não descarta duplicatas e processa a mesma mudança duas vezes | Média | Médio | `X-Event-Id` em todos os envios e documentação destacada no portal ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) |
| Vazamento de secret, por exemplo em log | Baixa | Alto | Secret por endpoint, rotação com 24h, mascaramento nos logs e revisão de segurança ([ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)) |
| A outbox cresce sem limite porque o arquivamento está fora do escopo (Q4) | Alta | Baixo | Índices em `status` e `created_at` e leitura em lotes pequenos. Retenção fica para outra entrega ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)) |
| A transação de `changeStatus` fica mais lenta | Baixa | Médio | Um único `INSERT` e o filtro antes da inserção, para não gravar o que ninguém vai receber ([ADR-007](adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md)) |
| Atraso na entrega e perda da Atlas | Média | Alto | Escopo enxuto (sem e-mail, painel ou rate limiting) e revisão de segurança já reservada no cronograma |

## 7. Decisões relacionadas

| ADR | Decisão |
| --- | --- |
| [ADR-001](adrs/ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL |
| [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) | Worker em processo separado, com polling de 2s |
| [ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md) | Retry com backoff exponencial e DLQ |
| [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint |
| [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | At-least-once com `X-Event-Id` |
| [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões do projeto |
| [ADR-007](adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md) | Payload em snapshot e filtro na inserção |
