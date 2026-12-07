# PRD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Autor** | Ricardo Gehrke Filho |
| **Dono do produto** | Marcos (Product Manager) |
| **Status** | Em revisão |
| **Data** | Semana da reunião técnica (a transcrição não informa a data) |
| **Revisores** | Larissa (Tech Lead), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. de Segurança) |
| **Origem** | Reunião técnica de quinta-feira, 09:00 (`TRANSCRICAO.md`) |
| **Documentos relacionados** | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md) |

---

## 1. Resumo e contexto

O Order Management System (OMS) gerencia o ciclo de vida dos pedidos dos nossos clientes B2B. Hoje, para saber se um pedido mudou de status, o cliente precisa consultar a API repetidamente.

Esta feature cria **notificações automáticas por webhook**. Sempre que o status de um pedido muda, a plataforma envia uma requisição HTTPS assinada para a URL que o cliente cadastrou, com o essencial da mudança. Basta o cliente cadastrar um endpoint e escolher quais status quer receber.

A demanda chegou formalmente de três clientes B2B ([09:00] Marcos). A entrega está estimada em **3 sprints** ([09:47] Larissa).

## 2. Problema e motivação

| Problema | Evidência |
| --- | --- |
| Os clientes descobrem as mudanças de status fazendo polling em `GET /orders`, o que deixa a integração **lenta e cara** para eles | [09:00] Marcos |
| Não há mecanismo de notificação externa no OMS | Código: nenhum módulo de eventos ou filas em `src/modules/` |
| Há **risco comercial concreto**: a Atlas Comercial sinalizou que pode migrar para um concorrente se a solução não sair até o fim do trimestre | [09:00] Marcos |
| Os clientes precisam de informação "em tempo real", que para eles significa **menos de 10 segundos**, sem atualizar manualmente | [09:02] Marcos |

A motivação é reter os clientes que pediram a feature e tornar a integração mais barata e reativa para toda a base B2B.

## 3. Público-alvo e cenários de uso

### 3.1 Públicos

| Público | Quem é | O que precisa |
| --- | --- | --- |
| **Cliente B2B integrador** | Times técnicos de Atlas Comercial, MaxDistribuição, Nova Cargo e futuros clientes ([09:00] Marcos) | Receber as mudanças de status rapidamente, com segurança e sem polling |
| **Usuário operador da plataforma** | Usuário autenticado no OMS que representa o cliente e cadastra webhooks pela API ([09:32] Marcos, [09:32] Larissa) | Cadastrar, ajustar e remover endpoints e consultar o histórico de entregas |
| **Administrador** | Usuário com role `ADMIN` ([09:36] Sofia) | Reprocessar notificações que falharam definitivamente, com registro de autoria |

### 3.2 Cenários

- **C1. Acompanhar a expedição.** Um cliente cadastra um webhook só para `SHIPPED` e `DELIVERED` ([09:33] Marcos). Quando o pedido é despachado, o sistema dele recebe a notificação em segundos e atualiza o rastreio, sem consultar a API.
- **C2. Cliente em manutenção.** O endpoint do cliente fica 2 horas fora do ar por manutenção planejada ([09:16] Diego). As notificações são reenviadas automaticamente e chegam quando ele volta.
- **C3. Notificação perdida em definitivo.** Um cliente ficou indisponível por mais de ~15h e as notificações esgotaram as tentativas. Depois que ele resolve o problema, um administrador reprocessa os eventos manualmente ([09:18] Diego).
- **C4. Secret vazada.** O cliente descobre que a secret apareceu num log da aplicação dele ([09:22] Diego). Ele pede uma nova pela API e tem 24h para atualizar os sistemas sem perder notificações ([09:21] Sofia).
- **C5. Diagnóstico.** O cliente diz que "não está recebendo". O operador consulta as últimas 100 entregas do endpoint, com resultado, resposta e tempo de resposta ([09:34] Marcos).

## 4. Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta | Fonte |
| --- | --- | --- | --- | --- |
| OBJ-1 | Notificar em "tempo real" | Tempo entre a mudança de status e a **primeira tentativa** de entrega, com o cliente disponível | **p95 < 10 segundos** | [09:02] Marcos, [09:10] Larissa |
| OBJ-2 | Reter os clientes que pediram a feature | Clientes solicitantes integrados por webhook | **3 de 3** (Atlas, MaxDistribuição, Nova Cargo), sem churn | [09:00] Marcos |
| OBJ-3 | Entregar no prazo comercial | Tempo até produção, incluindo a revisão de segurança | **3 sprints**, com o prazo de fim de novembro pedido pela Atlas | [09:45] Marcos, [09:47] Larissa |
| OBJ-4 | Não perder notificações | Eventos registrados que terminam entregues ou na DLQ, disponíveis para reprocessamento | **100%** | [09:06] Diego, [09:15] Diego |
| OBJ-5 | Reduzir o custo de integração por polling | Volume de chamadas a `GET /orders` dos clientes integrados | Queda após a adoção. **Meta numérica a definir** depois da medição inicial, porque a reunião não deu número | [09:00] Marcos |

**Como medir:** a fonte de cada métrica (logs e consultas) está no [FDD §8](FDD.md#8-observabilidade).

## 5. Escopo

### 5.1 Incluso

- Cadastro, listagem, edição e remoção de endpoints de webhook por customer.
- Escolha, por endpoint, de quais status de pedido notificar.
- Notificação automática em toda mudança de status de pedido.
- Assinatura das notificações, secret por endpoint e rotação de secret.
- Reenvio automático em caso de falha e fila de falhas definitivas (DLQ) com reprocessamento manual por administrador.
- Histórico das últimas entregas por endpoint.

### 5.2 Fora de escopo

| Item | Situação | Fonte |
| --- | --- | --- |
| **Notificação por e-mail** ao cliente quando o webhook dele falha repetidamente | Adiado para a próxima fase, depois de medir o impacto | [09:37] Larissa, [09:38] Marcos |
| **Dashboard visual** para o cliente ver os webhooks | Descartado nesta fase. É projeto separado do time de frontend | [09:39] Marcos, [09:40] Larissa |
| **Limite de envio** (rate limiting) por cliente | Em aberto: observar e decidir depois | [09:38] Diego, [09:39] Larissa |
| **Webhooks de entrada** (cliente enviando para nós) | Fora do escopo: só saída | [09:02] Marcos |
| **Garantia de entrega exatamente uma vez** | Descartada. O cliente pode receber duplicatas e precisa tratá-las | [09:25] Diego |
| **Garantia de ordem global** entre pedidos | Não oferecida. A ordem é só por pedido | [09:13] Larissa, [09:14] Marcos |
| **Itens do pedido** na notificação | Descartado. O cliente consulta o pedido se precisar | [09:43] Diego |
| **Arquivamento** do histórico de notificações | Fora desta feature | [09:08] Diego |
| **Notificação na criação** do pedido | Não discutido. Esta fase cobre só mudanças de status | Decisão do autor sobre [09:40] Bruno |

## 6. Requisitos funcionais

| ID | Requisito | Fonte |
| --- | --- | --- |
| PRD-FR-01 | O usuário cadastra um endpoint de webhook para um customer, informando URL e status de interesse. O customer é indicado na requisição, não deduzido do login | [09:31] Marcos, [09:32] Larissa |
| PRD-FR-02 | No cadastro, o sistema **gera a secret** do endpoint e a devolve ao usuário | [09:31] Marcos |
| PRD-FR-03 | O usuário lista os endpoints de um customer | [09:33] Bruno |
| PRD-FR-04 | O usuário edita um endpoint (URL, status de interesse, ativo/inativo) | [09:33] Bruno, [09:21] Sofia |
| PRD-FR-05 | O usuário remove um endpoint | [09:33] Bruno |
| PRD-FR-06 | Cada endpoint recebe só as mudanças para os status escolhidos. Se nenhum endpoint do customer quer aquele status, nada é enviado | [09:33] Marcos, [09:34] Bruno |
| PRD-FR-07 | Toda mudança de status de pedido gera uma notificação para os endpoints interessados | [09:06] Diego, [09:40] Bruno |
| PRD-FR-08 | A notificação traz identificador do evento, tipo, data e hora, pedido (id e número), status anterior e novo, customer e valor total, e **não traz os itens** | [09:43] Diego |
| PRD-FR-09 | Toda notificação é **assinada**, para o cliente confirmar origem e integridade | [09:19] Sofia, [09:20] Sofia |
| PRD-FR-10 | Toda notificação traz um **identificador único do evento**, que se repete em reenvios, para o cliente descartar duplicatas | [09:25] Diego |
| PRD-FR-11 | O usuário pede uma **nova secret**. A anterior continua válida por 24h | [09:21] Sofia |
| PRD-FR-12 | Uma notificação que falha é **reenviada automaticamente** em intervalos crescentes, por até ~15h | [09:15] Diego, [09:17] Diego |
| PRD-FR-13 | Quando as tentativas se esgotam, a notificação vai para uma **fila de falhas (DLQ)** com o motivo e a data da falha | [09:18] Diego |
| PRD-FR-14 | Um **administrador** reprocessa uma notificação da DLQ, e o sistema registra quem fez | [09:18] Diego, [09:36] Sofia |
| PRD-FR-15 | O usuário consulta as **últimas 100 entregas** de um endpoint, com sucesso ou falha, conteúdo enviado, resposta e tempo de resposta | [09:34] Marcos |
| PRD-FR-16 | Só são aceitas URLs **HTTPS**. URLs `http` são recusadas no cadastro | [09:23] Sofia |

## 7. Requisitos não funcionais

| ID | Requisito | Fonte |
| --- | --- | --- |
| PRD-NFR-01 | **Latência:** primeira tentativa de entrega em menos de 10s com o cliente disponível. A latência mínima de ~2s é aceita | [09:02] Marcos, [09:10] Larissa |
| PRD-NFR-02 | **Consistência:** nenhuma mudança de status pode acontecer sem que a notificação fique registrada | [09:40] Bruno, [09:41] Diego |
| PRD-NFR-03 | **Isolamento:** um cliente lento ou fora do ar não pode atrasar nem bloquear mudanças de status de pedidos | [09:04] Bruno |
| PRD-NFR-04 | **Garantia de entrega:** pelo menos uma vez (*at-least-once*). Duplicatas são possíveis e documentadas para os clientes | [09:24] Diego, [09:26] Marcos |
| PRD-NFR-05 | **Timeout:** um cliente que não responde em 10s é tratado como falha | [09:42] Diego |
| PRD-NFR-06 | **Tamanho:** uma notificação acima de 64 KB não é enviada e é tratada como erro, nunca truncada | [09:23] Sofia, [09:24] Diego |
| PRD-NFR-07 | **Segurança:** cada endpoint tem secret própria, sem secret global, e a comunicação é sempre por TLS | [09:21] Sofia, [09:23] Sofia |
| PRD-NFR-08 | **Ordem:** as notificações de um mesmo pedido saem na ordem das mudanças, sem garantia de ordem global | [09:12] Diego, [09:13] Larissa |
| PRD-NFR-09 | **Operação:** o envio roda em processo separado da API, para não ser interrompido por reinícios dela | [09:11] Diego |
| PRD-NFR-10 | **Manutenibilidade:** a feature segue os padrões do projeto e não adiciona infraestrutura nova | [09:07] Diego, [09:30] Larissa |
| PRD-NFR-11 | **Autorização:** a gestão de webhooks aceita qualquer usuário autenticado, e o reprocessamento da DLQ exige `ADMIN` | [09:36] Sofia, [09:37] Sofia |

## 8. Decisões e trade-offs principais

O detalhamento de cada decisão está nos ADRs. Aqui ficam só os efeitos no produto.

| Decisão | O que ganhamos | O que aceitamos | ADR |
| --- | --- | --- | --- |
| Notificação assíncrona via outbox, nunca dentro da mudança de status | Pedidos nunca ficam travados por cliente lento, e nenhuma notificação se perde | Latência mínima de ~2s | [ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| 5 reenvios em até ~15h, depois DLQ com reprocessamento manual | Cobre indisponibilidades longas, como manutenções | Atrasos de horas em casos extremos e intervenção manual depois disso | [ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md) |
| Assinatura com secret por endpoint e rotação de 24h | Um vazamento afeta um só endpoint e é resolvido sem indisponibilidade | O cliente precisa validar a assinatura | [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) |
| Entrega "pelo menos uma vez" | Simplicidade e robustez, seguindo o padrão de mercado | O cliente precisa descartar duplicatas | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Reuso dos padrões do projeto | Entrega mais rápida e manutenção mais simples | Observabilidade limitada a logs estruturados | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |
| Notificação com o retrato do momento da mudança e sem itens | O conteúdo é fiel ao momento da transição e o envio fica leve | O cliente precisa de uma chamada extra para os detalhes | [ADR-007](adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md) |

## 9. Dependências

| Dependência | Tipo | Detalhe | Fonte |
| --- | --- | --- | --- |
| Fluxo de mudança de status de pedidos | Interna (código) | A notificação nasce na transação de `changeStatus` em `src/modules/orders/order.service.ts` | [09:40] Bruno |
| Autenticação e roles existentes | Interna (código) | JWT e `requireRole` em `src/middlewares/auth.middleware.ts`, roles `ADMIN`/`OPERATOR` em `prisma/schema.prisma` | [09:36] Larissa |
| Banco MySQL atual | Infraestrutura | Novas tabelas no mesmo banco, sem infraestrutura adicional | [09:07] Diego |
| Novo processo de envio (worker) | Operação | Precisa ser implantado e monitorado ao lado da API | [09:11] Larissa |
| Revisão de segurança | Pessoas | A Sofia reserva pelo menos 2 dias úteis antes do deploy para revisar a assinatura e a geração de secret | [09:46] Sofia |
| Portal do desenvolvedor | Pessoas / documentação | O Marcos documenta a integração, com destaque para a deduplicação | [09:26] Marcos, [09:40] Marcos |
| Lado do cliente | Externa | Endpoint HTTPS, validação da assinatura e descarte de duplicatas | [09:23] Sofia, [09:25] Diego |

## 10. Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| **Atraso na entrega e perda da Atlas** (ameaça de migração) | Média | Alto | Escopo enxuto (sem e-mail, dashboard ou rate limiting), estimativa de 3 sprints já com a revisão de segurança e prazo confirmado com o cliente ([09:47] Marcos) |
| **Cliente processa duplicatas** porque não implementa a deduplicação | Média | Médio | Identificador único em toda notificação e documentação destacada no portal ([09:26] Marcos) |
| **Endpoint lento de um cliente atrasa as notificações de outros** | Média | Alto | Envio em paralelo isolado por endpoint ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md)), validado por critério de aceite técnico ([FDD CA-06](FDD.md#12-critérios-de-aceite-técnicos)) |
| **Vazamento de secret** | Baixa | Alto | Secret por endpoint, rotação com 24h de transição, secret nunca registrada em log e revisão de segurança |
| **Cliente sobrecarregado** por muitas notificações em sequência (ex.: 50 pedidos mudando em 1 minuto) | Baixa | Médio | Cada endpoint recebe uma requisição por vez. Rate limiting fica para depois, conforme o uso real ([09:38] Diego) |
| **Cliente não percebe que o webhook está falhando**, porque o e-mail de alerta foi adiado | Média | Médio | Histórico de entregas consultável e reprocessamento pela DLQ. O e-mail volta para avaliação na próxima fase ([09:37] Larissa) |
| **Notificações chegam fora de ordem** quando há reenvio | Média | Baixo | Cada notificação traz status anterior, status novo e data e hora, para o cliente reconciliar ([RFC Q6](RFC.md#52-surgidas-na-elaboração-desta-proposta-o-time-precisa-confirmar)) |

## 11. Critérios de aceitação

| ID | Critério |
| --- | --- |
| AC-01 | **Dado** um endpoint cadastrado para `SHIPPED`, **quando** um pedido do customer muda para `SHIPPED`, **então** o endpoint recebe uma notificação assinada em menos de 10s |
| AC-02 | **Dado** um endpoint que só assina `DELIVERED`, **quando** o pedido muda para `PAID`, **então** nenhuma notificação é enviada a ele |
| AC-03 | **Dado** um cadastro com URL `http`, **quando** o usuário tenta salvar, **então** o sistema recusa com erro de validação |
| AC-04 | **Dado** um endpoint recém-criado, **então** a resposta do cadastro traz a secret gerada pelo sistema, e a listagem não a exibe |
| AC-05 | **Dado** um endpoint fora do ar, **quando** ocorre uma mudança de status, **então** a notificação é reenviada automaticamente e entregue quando o endpoint volta, dentro da janela de ~15h |
| AC-06 | **Dado** que as tentativas se esgotaram, **então** a notificação aparece na DLQ com o motivo e a data da falha |
| AC-07 | **Dado** um item na DLQ, **quando** um `ADMIN` pede o reprocessamento, **então** a notificação volta para a fila de envio e o autor fica registrado. **Quando** um usuário sem `ADMIN` tenta, **então** recebe acesso negado |
| AC-08 | **Dado** um pedido de rotação, **então** uma secret nova é devolvida e as notificações continuam validáveis com a anterior por 24h |
| AC-09 | **Dado** um endpoint com entregas, **quando** o usuário consulta o histórico, **então** vê até as 100 mais recentes, com resultado, resposta e tempo de resposta |
| AC-10 | **Dado** um reenvio da mesma notificação, **então** ela traz o mesmo identificador de evento do envio original |
| AC-11 | **Dado** um cliente fora do ar, **quando** pedidos dele mudam de status, **então** as mudanças de status acontecem normalmente, sem erro nem lentidão perceptível |

Os critérios técnicos detalhados estão no [FDD §12](FDD.md#12-critérios-de-aceite-técnicos).

## 12. Estratégia de testes e validação

| Camada | O que valida | Como |
| --- | --- | --- |
| **Unitário** | Assinatura, cálculo dos intervalos de reenvio, limite de 64 KB, classificação de respostas | Vitest, já usado no projeto (`vitest.config.ts`) |
| **Integração da API** | CRUD, validação de HTTPS, autorização do reprocessamento, histórico, geração do evento na mudança de status e rollback | Supertest com banco real, no padrão de `tests/orders.test.ts` |
| **Ponta a ponta do envio** | Entrega em menos de 10s, reenvios, DLQ, isolamento entre endpoints lentos e rápidos | Worker contra servidores HTTP locais simulando clientes (rápido, lento, fora do ar) |
| **Regressão** | O fluxo atual de pedidos continua igual | Suíte existente (`tests/orders.test.ts`, `tests/auth.test.ts`) passando |
| **Segurança** | Assinatura, geração e rotação de secret, ausência de secret em logs | Revisão da Sofia, pelo menos 2 dias úteis antes do deploy ([09:46] Sofia) |
| **Validação pós-lançamento** | Metas OBJ-1, OBJ-2 e OBJ-4 | Logs e consultas descritos no [FDD §8](FDD.md#8-observabilidade). Acompanhamento da adoção pelos 3 clientes junto ao PM ([09:49] Marcos) |
