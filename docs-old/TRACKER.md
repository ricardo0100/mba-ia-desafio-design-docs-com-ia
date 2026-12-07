# Tracker de Rastreabilidade

Este tracker liga cada item registrado no pacote de documentos (PRD, RFC, FDD e ADRs) à sua origem: a transcrição da reunião (`TRANSCRICAO.md`) ou o código-fonte da aplicação.

**Como ler:**

- **Fonte `TRANSCRICAO`:** a Localização indica o timestamp e quem falou, no formato `[hh:mm] Nome`. Quando o item depende de mais de uma fala, a principal vem primeiro.
- **Fonte `CODIGO`:** a Localização é o caminho de um arquivo que existe no repositório.
- **Marcador `[ESCOLHA]`:** o item foi preenchido pelo autor porque a reunião não o detalhou. A Localização aponta a fala ou o arquivo que serve de base para a escolha.

**Resumo:** 325 itens rastreados, 85% com origem na transcrição e 50 no código. Detalhes na seção [Estatísticas](#estatísticas).

---

## PRD (`docs-old/PRD.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | `docs-old/PRD.md` | Contexto | Três clientes B2B (Atlas, MaxDistribuição, Nova Cargo) pediram notificação de mudança de status | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | `docs-old/PRD.md` | Problema | Clientes fazem polling em `GET /orders`, o que deixa a integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-03 | `docs-old/PRD.md` | Problema | Risco de a Atlas migrar para concorrente se não houver entrega até o fim do trimestre | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-04 | `docs-old/PRD.md` | Restrição | "Tempo real" para os clientes significa menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-CTX-05 | `docs-old/PRD.md` | Problema | O OMS não tem módulo de eventos, filas ou notificação externa | CODIGO | src/app.ts |
| PRD-CTX-06 | `docs-old/PRD.md` | Restrição | Estimativa de entrega em 3 sprints | TRANSCRICAO | [09:47] Larissa |
| PRD-PUB-01 | `docs-old/PRD.md` | Público-alvo | Cliente B2B integrador recebe as notificações | TRANSCRICAO | [09:00] Marcos |
| PRD-PUB-02 | `docs-old/PRD.md` | Público-alvo | Usuário operador representa o cliente e cadastra webhooks pela API com JWT | TRANSCRICAO | [09:32] Marcos |
| PRD-PUB-03 | `docs-old/PRD.md` | Público-alvo | Administrador (role ADMIN) faz o replay da DLQ | TRANSCRICAO | [09:36] Sofia |
| PRD-CEN-01 | `docs-old/PRD.md` | Cenário | Cliente assina só `SHIPPED` e `DELIVERED` | TRANSCRICAO | [09:33] Marcos |
| PRD-CEN-02 | `docs-old/PRD.md` | Cenário | Endpoint em manutenção planejada por 2h recebe tudo via retry | TRANSCRICAO | [09:16] Diego |
| PRD-CEN-03 | `docs-old/PRD.md` | Cenário | Administrador reprocessa notificações que esgotaram as tentativas | TRANSCRICAO | [09:18] Diego |
| PRD-CEN-04 | `docs-old/PRD.md` | Cenário | Cliente vaza a secret em log e faz a rotação | TRANSCRICAO | [09:22] Diego; [09:21] Sofia |
| PRD-CEN-05 | `docs-old/PRD.md` | Cenário | Operador diagnostica o problema pelo histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-OBJ-1 | `docs-old/PRD.md` | Métrica | p95 abaixo de 10s até a primeira tentativa de entrega | TRANSCRICAO | [09:02] Marcos; [09:10] Larissa |
| PRD-OBJ-2 | `docs-old/PRD.md` | Métrica | 3 de 3 clientes solicitantes integrados, sem churn | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-3 | `docs-old/PRD.md` | Métrica | Entrega em 3 sprints, dentro do prazo de fim de novembro | TRANSCRICAO | [09:45] Marcos; [09:47] Larissa |
| PRD-OBJ-4 | `docs-old/PRD.md` | Métrica | [ESCOLHA] 100% dos eventos terminam entregues ou na DLQ (derivado da garantia da outbox e da DLQ) | TRANSCRICAO | [09:06] Diego; [09:15] Diego |
| PRD-OBJ-5 | `docs-old/PRD.md` | Métrica | Redução do polling, com meta numérica a definir | TRANSCRICAO | [09:00] Marcos |
| PRD-OUT-01 | `docs-old/PRD.md` | Fora de escopo | E-mail ao cliente em caso de falhas, adiado para a próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-OUT-02 | `docs-old/PRD.md` | Fora de escopo | Dashboard visual para o cliente | TRANSCRICAO | [09:40] Larissa |
| PRD-OUT-03 | `docs-old/PRD.md` | Fora de escopo | Rate limiting de saída ("observar e decidir depois") | TRANSCRICAO | [09:39] Larissa |
| PRD-OUT-04 | `docs-old/PRD.md` | Fora de escopo | Webhooks de entrada (inbound) | TRANSCRICAO | [09:02] Marcos |
| PRD-OUT-05 | `docs-old/PRD.md` | Fora de escopo | Garantia exactly-once | TRANSCRICAO | [09:25] Diego |
| PRD-OUT-06 | `docs-old/PRD.md` | Fora de escopo | Ordem global entre pedidos | TRANSCRICAO | [09:13] Larissa; [09:14] Marcos |
| PRD-OUT-07 | `docs-old/PRD.md` | Fora de escopo | Itens do pedido no payload | TRANSCRICAO | [09:43] Diego |
| PRD-OUT-08 | `docs-old/PRD.md` | Fora de escopo | Arquivamento do histórico (~30 dias) | TRANSCRICAO | [09:08] Diego |
| PRD-OUT-09 | `docs-old/PRD.md` | Fora de escopo | [ESCOLHA] Notificação na criação do pedido (a reunião só tratou do `changeStatus`) | TRANSCRICAO | [09:40] Bruno |
| PRD-FR-01 | `docs-old/PRD.md` | Requisito Funcional | Cadastrar endpoint com URL e status; o customer é informado na requisição, não vem do JWT | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| PRD-FR-02 | `docs-old/PRD.md` | Requisito Funcional | O sistema gera a secret e a devolve na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | `docs-old/PRD.md` | Requisito Funcional | Listar os endpoints de um customer | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | `docs-old/PRD.md` | Requisito Funcional | Editar endpoint (URL, status, ativo/inativo) | TRANSCRICAO | [09:33] Bruno; [09:21] Sofia |
| PRD-FR-05 | `docs-old/PRD.md` | Requisito Funcional | Remover endpoint | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | `docs-old/PRD.md` | Requisito Funcional | Filtro por status; se nenhum endpoint quer o status, nada é enviado | TRANSCRICAO | [09:33] Marcos; [09:34] Bruno |
| PRD-FR-07 | `docs-old/PRD.md` | Requisito Funcional | Toda mudança de status gera notificação para os endpoints interessados | TRANSCRICAO | [09:06] Diego; [09:40] Bruno |
| PRD-FR-08 | `docs-old/PRD.md` | Requisito Funcional | Conteúdo da notificação: evento, tipo, data, pedido, status, customer e total, sem itens | TRANSCRICAO | [09:43] Diego |
| PRD-FR-09 | `docs-old/PRD.md` | Requisito Funcional | Notificação assinada (origem e integridade) | TRANSCRICAO | [09:19] Sofia; [09:20] Sofia |
| PRD-FR-10 | `docs-old/PRD.md` | Requisito Funcional | Identificador único do evento, repetido em reenvios | TRANSCRICAO | [09:25] Diego |
| PRD-FR-11 | `docs-old/PRD.md` | Requisito Funcional | Rotação de secret com a anterior válida por 24h | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-12 | `docs-old/PRD.md` | Requisito Funcional | Reenvio automático em intervalos crescentes por até ~15h | TRANSCRICAO | [09:15] Diego; [09:17] Diego |
| PRD-FR-13 | `docs-old/PRD.md` | Requisito Funcional | Fila de falhas (DLQ) com o motivo e a data da falha | TRANSCRICAO | [09:18] Diego |
| PRD-FR-14 | `docs-old/PRD.md` | Requisito Funcional | Reprocessamento da DLQ por ADMIN, registrando quem fez | TRANSCRICAO | [09:36] Sofia; [09:18] Diego |
| PRD-FR-15 | `docs-old/PRD.md` | Requisito Funcional | Histórico das últimas 100 entregas, com resposta e tempo de resposta | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-16 | `docs-old/PRD.md` | Requisito Funcional | Só URLs HTTPS; `http` é recusado no cadastro | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-01 | `docs-old/PRD.md` | Requisito Não Funcional | Primeira tentativa em menos de 10s; latência mínima de ~2s aceita | TRANSCRICAO | [09:10] Larissa; [09:02] Marcos |
| PRD-NFR-02 | `docs-old/PRD.md` | Requisito Não Funcional | Nenhuma mudança de status sem notificação registrada | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| PRD-NFR-03 | `docs-old/PRD.md` | Requisito Não Funcional | Cliente lento não bloqueia mudanças de status | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-04 | `docs-old/PRD.md` | Requisito Não Funcional | Entrega at-least-once, com duplicatas documentadas | TRANSCRICAO | [09:24] Diego; [09:26] Marcos |
| PRD-NFR-05 | `docs-old/PRD.md` | Requisito Não Funcional | Timeout de 10s conta como falha | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-06 | `docs-old/PRD.md` | Requisito Não Funcional | Limite de 64 KB; acima disso é erro, sem truncar | TRANSCRICAO | [09:24] Larissa; [09:23] Sofia |
| PRD-NFR-07 | `docs-old/PRD.md` | Requisito Não Funcional | Secret por endpoint e TLS obrigatório | TRANSCRICAO | [09:21] Sofia; [09:23] Sofia |
| PRD-NFR-08 | `docs-old/PRD.md` | Requisito Não Funcional | Ordem só por pedido, sem ordem global | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-09 | `docs-old/PRD.md` | Requisito Não Funcional | Envio em processo separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-10 | `docs-old/PRD.md` | Requisito Não Funcional | Padrões do projeto, sem infraestrutura nova | TRANSCRICAO | [09:30] Larissa; [09:07] Diego |
| PRD-NFR-11 | `docs-old/PRD.md` | Requisito Não Funcional | CRUD aceita qualquer role autenticada; replay exige ADMIN | TRANSCRICAO | [09:37] Sofia; [09:36] Sofia |
| PRD-DEC-01 | `docs-old/PRD.md` | Trade-off | Envio assíncrono via outbox, com latência mínima de ~2s | TRANSCRICAO | [09:06] Diego; [09:10] Larissa |
| PRD-DEC-02 | `docs-old/PRD.md` | Trade-off | 5 reenvios em ~15h e depois DLQ manual | TRANSCRICAO | [09:17] Larissa |
| PRD-DEC-03 | `docs-old/PRD.md` | Trade-off | Secret por endpoint com rotação; o cliente valida a assinatura | TRANSCRICAO | [09:22] Sofia |
| PRD-DEC-04 | `docs-old/PRD.md` | Trade-off | At-least-once; o cliente deduplica | TRANSCRICAO | [09:26] Larissa |
| PRD-DEC-05 | `docs-old/PRD.md` | Trade-off | Reuso dos padrões; observabilidade limitada a logs | TRANSCRICAO | [09:30] Larissa |
| PRD-DEC-06 | `docs-old/PRD.md` | Trade-off | Snapshot sem itens; o cliente faz chamada extra para os detalhes | TRANSCRICAO | [09:52] Larissa; [09:43] Diego |
| PRD-DEP-01 | `docs-old/PRD.md` | Dependência | A notificação nasce na transação de `changeStatus` | CODIGO | src/modules/orders/order.service.ts |
| PRD-DEP-02 | `docs-old/PRD.md` | Dependência | JWT e `requireRole` existentes | CODIGO | src/middlewares/auth.middleware.ts |
| PRD-DEP-03 | `docs-old/PRD.md` | Dependência | Roles ADMIN e OPERATOR já existem | CODIGO | prisma/schema.prisma |
| PRD-DEP-04 | `docs-old/PRD.md` | Dependência | MySQL atual, sem infraestrutura adicional | TRANSCRICAO | [09:07] Diego |
| PRD-DEP-05 | `docs-old/PRD.md` | Dependência | Novo processo worker para implantar | TRANSCRICAO | [09:11] Larissa |
| PRD-DEP-06 | `docs-old/PRD.md` | Dependência | Revisão de segurança da Sofia (≥ 2 dias úteis) | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-07 | `docs-old/PRD.md` | Dependência | Documentação no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |
| PRD-DEP-08 | `docs-old/PRD.md` | Dependência | Cliente precisa de HTTPS, validar o HMAC e deduplicar | TRANSCRICAO | [09:25] Diego; [09:23] Sofia |
| PRD-RISK-01 | `docs-old/PRD.md` | Risco | Atraso na entrega e perda da Atlas | TRANSCRICAO | [09:00] Marcos |
| PRD-RISK-02 | `docs-old/PRD.md` | Risco | Cliente não deduplica e processa duplicatas | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-03 | `docs-old/PRD.md` | Risco | [ESCOLHA] Endpoint lento atrasa outros clientes (análise sobre worker único e timeout) | TRANSCRICAO | [09:42] Diego; [09:12] Diego |
| PRD-RISK-04 | `docs-old/PRD.md` | Risco | Vazamento de secret | TRANSCRICAO | [09:22] Diego |
| PRD-RISK-05 | `docs-old/PRD.md` | Risco | Cliente sobrecarregado (50 pedidos em 1 minuto) | TRANSCRICAO | [09:38] Diego |
| PRD-RISK-06 | `docs-old/PRD.md` | Risco | Cliente não percebe as falhas porque o e-mail foi adiado | TRANSCRICAO | [09:37] Larissa |
| PRD-RISK-07 | `docs-old/PRD.md` | Risco | [ESCOLHA] Notificações fora de ordem quando há reenvio | TRANSCRICAO | [09:12] Diego |
| PRD-AC-01 | `docs-old/PRD.md` | Critério de aceite | Notificação de `SHIPPED` em menos de 10s | TRANSCRICAO | [09:02] Marcos |
| PRD-AC-02 | `docs-old/PRD.md` | Critério de aceite | Status não assinado não é enviado | TRANSCRICAO | [09:34] Bruno |
| PRD-AC-03 | `docs-old/PRD.md` | Critério de aceite | URL `http` é recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-AC-04 | `docs-old/PRD.md` | Critério de aceite | Secret devolvida na criação e oculta na listagem | TRANSCRICAO | [09:31] Marcos |
| PRD-AC-05 | `docs-old/PRD.md` | Critério de aceite | Reenvio automático até ~15h | TRANSCRICAO | [09:17] Diego |
| PRD-AC-06 | `docs-old/PRD.md` | Critério de aceite | Item na DLQ com o motivo e a data | TRANSCRICAO | [09:18] Diego |
| PRD-AC-07 | `docs-old/PRD.md` | Critério de aceite | Replay só por ADMIN, com autor registrado | TRANSCRICAO | [09:36] Sofia |
| PRD-AC-08 | `docs-old/PRD.md` | Critério de aceite | Rotação mantém a secret anterior válida por 24h | TRANSCRICAO | [09:21] Sofia |
| PRD-AC-09 | `docs-old/PRD.md` | Critério de aceite | Histórico com até 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-AC-10 | `docs-old/PRD.md` | Critério de aceite | Reenvio mantém o mesmo identificador de evento | TRANSCRICAO | [09:25] Diego |
| PRD-AC-11 | `docs-old/PRD.md` | Critério de aceite | Cliente fora do ar não afeta as mudanças de status | TRANSCRICAO | [09:04] Bruno |
| PRD-TEST-01 | `docs-old/PRD.md` | Teste | Testes unitários com Vitest, já usado no projeto | CODIGO | vitest.config.ts |
| PRD-TEST-02 | `docs-old/PRD.md` | Teste | Integração com Supertest e banco real, no padrão existente | CODIGO | tests/orders.test.ts |
| PRD-TEST-03 | `docs-old/PRD.md` | Teste | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-TEST-04 | `docs-old/PRD.md` | Teste | Acompanhamento da adoção pelos clientes com o PM | TRANSCRICAO | [09:49] Marcos |

## RFC (`docs-old/RFC.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| RFC-META-01 | `docs-old/RFC.md` | Metadado | Revisores são os 5 participantes da reunião | TRANSCRICAO | [09:00] Larissa |
| RFC-CTX-01 | `docs-old/RFC.md` | Contexto | Transação de mudança de status "já é pesada" | TRANSCRICAO | [09:04] Bruno |
| RFC-CTX-02 | `docs-old/RFC.md` | Contexto | `changeStatus` atualiza pedido, histórico e estoque dentro de `$transaction` | CODIGO | src/modules/orders/order.service.ts |
| RFC-CTX-03 | `docs-old/RFC.md` | Restrição | Time pequeno; evitar infraestrutura nova | TRANSCRICAO | [09:07] Diego |
| RFC-CTX-04 | `docs-old/RFC.md` | Restrição | Webhooks só de saída | TRANSCRICAO | [09:02] Marcos |
| RFC-COMP-01 | `docs-old/RFC.md` | Decisão | Outbox transacional, com rollback se a gravação falhar | TRANSCRICAO | [09:06] Diego; [09:40] Bruno |
| RFC-COMP-02 | `docs-old/RFC.md` | Decisão | Snapshot e filtro de status na inserção | TRANSCRICAO | [09:52] Larissa; [09:34] Bruno |
| RFC-COMP-03 | `docs-old/RFC.md` | Decisão | Worker separado com polling de 2s e instância única | TRANSCRICAO | [09:11] Diego; [09:09] Diego |
| RFC-COMP-04 | `docs-old/RFC.md` | Decisão | Timeout de 10s, 5 retentativas e DLQ com replay | TRANSCRICAO | [09:17] Larissa; [09:42] Diego |
| RFC-COMP-05 | `docs-old/RFC.md` | Decisão | HMAC-SHA256, secret por endpoint, rotação de 24h e HTTPS | TRANSCRICAO | [09:22] Sofia |
| RFC-COMP-06 | `docs-old/RFC.md` | Decisão | At-least-once com `X-Event-Id` | TRANSCRICAO | [09:26] Larissa |
| RFC-COMP-07 | `docs-old/RFC.md` | Decisão | Reuso dos padrões do projeto e prefixo `WEBHOOK_` | TRANSCRICAO | [09:30] Larissa |
| RFC-API-01 | `docs-old/RFC.md` | Requisito Funcional | CRUD de webhooks por customer | TRANSCRICAO | [09:33] Bruno; [09:31] Marcos |
| RFC-API-02 | `docs-old/RFC.md` | Requisito Funcional | Rotação de secret | TRANSCRICAO | [09:21] Sofia |
| RFC-API-03 | `docs-old/RFC.md` | Requisito Funcional | Histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| RFC-API-04 | `docs-old/RFC.md` | Requisito Funcional | Replay da DLQ por ADMIN com auditoria | TRANSCRICAO | [09:35] Diego; [09:36] Sofia |
| RFC-API-05 | `docs-old/RFC.md` | Contrato | Headers `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id` | TRANSCRICAO | [09:44] Diego; [09:44] Sofia |
| RFC-GAR-01 | `docs-old/RFC.md` | Restrição | [ESCOLHA] Criação do pedido não gera evento | TRANSCRICAO | [09:40] Bruno |
| RFC-GAR-02 | `docs-old/RFC.md` | Restrição | Retry fica fora da meta de 10s (mínimo de 1 min) | TRANSCRICAO | [09:17] Diego |
| RFC-GAR-03 | `docs-old/RFC.md` | Restrição | Ordem só por pedido e com worker único | TRANSCRICAO | [09:13] Larissa |
| RFC-ALT-01 | `docs-old/RFC.md` | Alternativa | Envio síncrono no `changeStatus`, descartado: trava a transação | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| RFC-ALT-02 | `docs-old/RFC.md` | Alternativa | Redis Streams, descartado: infraestrutura nova e overengineering | TRANSCRICAO | [09:07] Diego; [09:07] Larissa |
| RFC-ALT-03 | `docs-old/RFC.md` | Alternativa | Trigger ou notificação do banco, descartado: o MySQL não notifica processo externo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | `docs-old/RFC.md` | Alternativa | Worker dentro da API, descartado: morre junto com a API | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | `docs-old/RFC.md` | Alternativa | Retry indefinido ou só 3 tentativas, descartados | TRANSCRICAO | [09:15] Diego; [09:16] Diego |
| RFC-ALT-06 | `docs-old/RFC.md` | Alternativa | Secret global, descartada: um vazamento compromete todos | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-07 | `docs-old/RFC.md` | Alternativa | Exactly-once, descartado: exige coordenação dos dois lados | TRANSCRICAO | [09:25] Diego |
| RFC-Q-01 | `docs-old/RFC.md` | Questão em aberto | Rate limiting de saída | TRANSCRICAO | [09:39] Larissa; [09:38] Diego |
| RFC-Q-02 | `docs-old/RFC.md` | Questão em aberto | Múltiplos workers com ordem (partição ou lock) | TRANSCRICAO | [09:13] Diego |
| RFC-Q-03 | `docs-old/RFC.md` | Questão em aberto | E-mail de alerta na próxima fase | TRANSCRICAO | [09:37] Larissa |
| RFC-Q-04 | `docs-old/RFC.md` | Questão em aberto | Arquivamento da outbox (~30 dias) | TRANSCRICAO | [09:08] Diego |
| RFC-Q-05 | `docs-old/RFC.md` | Questão em aberto | Endurecer as permissões do CRUD | TRANSCRICAO | [09:37] Sofia |
| RFC-Q-06 | `docs-old/RFC.md` | Questão em aberto | [ESCOLHA] Retry quebra a ordem por pedido; proposta: aceitar e documentar | TRANSCRICAO | [09:12] Diego; [09:43] Diego |
| RFC-Q-07 | `docs-old/RFC.md` | Questão em aberto | [ESCOLHA] Cliente lento atrasa os outros; proposta: paralelo por `webhook_id` | TRANSCRICAO | [09:42] Diego; [09:12] Diego |
| RFC-Q-08 | `docs-old/RFC.md` | Questão em aberto | [ESCOLHA] Proteção da secret em repouso, a definir na revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| RFC-Q-09 | `docs-old/RFC.md` | Questão em aberto | [ESCOLHA] Remoção de webhook lógica ou física; proposta: lógica, para preservar o histórico | TRANSCRICAO | [09:33] Bruno |
| RFC-IMP-01 | `docs-old/RFC.md` | Impacto | Registro do módulo nas rotas e na composição da aplicação | CODIGO | src/routes/index.ts |
| RFC-IMP-02 | `docs-old/RFC.md` | Impacto | Novo processo `npm run worker` para operar | TRANSCRICAO | [09:11] Larissa |
| RFC-IMP-03 | `docs-old/RFC.md` | Impacto | Clientes documentados no portal sobre deduplicação | TRANSCRICAO | [09:26] Marcos |
| RFC-IMP-04 | `docs-old/RFC.md` | Impacto | Prazo de 3 sprints com ≥ 2 dias de revisão de segurança | TRANSCRICAO | [09:46] Sofia; [09:46] Larissa |
| RFC-RISK-01 | `docs-old/RFC.md` | Risco | Endpoint lento atrasa os outros clientes | TRANSCRICAO | [09:42] Diego |
| RFC-RISK-02 | `docs-old/RFC.md` | Risco | Cliente não deduplica | TRANSCRICAO | [09:25] Sofia |
| RFC-RISK-03 | `docs-old/RFC.md` | Risco | Vazamento de secret | TRANSCRICAO | [09:22] Diego |
| RFC-RISK-04 | `docs-old/RFC.md` | Risco | Outbox cresce sem limite | TRANSCRICAO | [09:08] Diego |
| RFC-RISK-05 | `docs-old/RFC.md` | Risco | Transação de `changeStatus` mais lenta | TRANSCRICAO | [09:04] Bruno |
| RFC-RISK-06 | `docs-old/RFC.md` | Risco | Atraso e perda da Atlas | TRANSCRICAO | [09:00] Marcos |

## ADRs (`docs-old/adrs/`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001 | `docs-old/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Outbox no MySQL, na mesma transação de `orders` e `order_status_history` | TRANSCRICAO | [09:06] Diego; [09:08] Larissa |
| ADR-001-DEC-02 | `docs-old/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Falha ao gravar na outbox desfaz a transação | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| ADR-001-DEC-03 | `docs-old/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Índices em `status` e `created_at`; leitura em lotes pequenos | TRANSCRICAO | [09:08] Diego |
| ADR-001-DEC-04 | `docs-old/adrs/ADR-001-outbox-no-mysql.md` | Decisão | IDs UUID, seguindo o padrão do projeto | TRANSCRICAO | [09:51] Larissa |
| ADR-001-CTX-01 | `docs-old/adrs/ADR-001-outbox-no-mysql.md` | Contexto | `changeStatus` roda em `prisma.$transaction` | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-CTX-02 | `docs-old/adrs/ADR-001-outbox-no-mysql.md` | Contexto | Débito e reposição de estoque via `shouldDebitStock` e `shouldReplenishStock` | CODIGO | src/modules/orders/order.status.ts |
| ADR-001-CTX-03 | `docs-old/adrs/ADR-001-outbox-no-mysql.md` | Contexto | Todos os models usam UUID `Char(36)` | CODIGO | prisma/schema.prisma |
| ADR-001-ALT-01 | `docs-old/adrs/ADR-001-outbox-no-mysql.md` | Alternativa | Envio síncrono, descartado | TRANSCRICAO | [09:04] Bruno |
| ADR-001-ALT-02 | `docs-old/adrs/ADR-001-outbox-no-mysql.md` | Alternativa | Redis Streams ou Redis Cluster, descartado | TRANSCRICAO | [09:07] Diego |
| ADR-001-CON-01 | `docs-old/adrs/ADR-001-outbox-no-mysql.md` | Trade-off | Arquivamento das linhas entregues fica fora do escopo | TRANSCRICAO | [09:08] Diego |
| ADR-002 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Polling a cada 2s; latência mínima de 2s aceita | TRANSCRICAO | [09:09] Diego; [09:10] Larissa |
| ADR-002-DEC-02 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Worker em processo separado da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-DEC-03 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Entry point `src/worker.ts` e script `npm run worker` (a criar) | TRANSCRICAO | [09:11] Larissa |
| ADR-002-DEC-04 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Lógica do processamento dentro do módulo webhooks | TRANSCRICAO | [09:28] Bruno |
| ADR-002-DEC-05 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | `PrismaClient` próprio, com a mesma `DATABASE_URL` | TRANSCRICAO | [09:30] Bruno; [09:11] Diego |
| ADR-002-DEC-06 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Instância única; ordem por `order_id` | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| ADR-002-CTX-01 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | Único entry point atual da aplicação | CODIGO | src/server.ts |
| ADR-002-CTX-02 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | Fábrica `createPrismaClient()` reaproveitada | CODIGO | src/config/database.ts |
| ADR-002-CTX-03 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | Scripts atuais apontam só para o servidor | CODIGO | package.json |
| ADR-002-ALT-01 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa | Trigger ou LISTEN/NOTIFY, descartado | TRANSCRICAO | [09:09] Diego; [09:09] Bruno |
| ADR-002-ALT-02 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa | Worker no processo da API, descartado | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT-03 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa | Múltiplos workers, adiado | TRANSCRICAO | [09:13] Diego |
| ADR-002-CON-01 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Trade-off | Meta de 10s vale só para a primeira tentativa com o cliente disponível | TRANSCRICAO | [09:09] Diego; [09:17] Diego |
| ADR-002-CON-02 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Trade-off | [ESCOLHA] Retry quebra a ordem; aceitar e reconciliar por `from_status`, `to_status` e `timestamp` | TRANSCRICAO | [09:43] Diego |
| ADR-002-CON-03 | `docs-old/adrs/ADR-002-worker-separado-em-polling.md` | Trade-off | [ESCOLHA] Cliente lento atrasa os outros; mitigação: paralelo por `webhook_id` | TRANSCRICAO | [09:42] Diego; [09:08] Diego |
| ADR-003 | `docs-old/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | 5 retentativas com backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| ADR-003-DEC-02 | `docs-old/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | [ESCOLHA] "5 tentativas" interpretado como 1 envio inicial + 5 retentativas (~15h) | TRANSCRICAO | [09:17] Diego |
| ADR-003-DEC-03 | `docs-old/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | Timeout de 10s conta como falha | TRANSCRICAO | [09:42] Diego |
| ADR-003-DEC-04 | `docs-old/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | DLQ em tabela `webhook_dead_letter` com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| ADR-003-DEC-05 | `docs-old/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | Replay manual por endpoint admin | TRANSCRICAO | [09:18] Diego; [09:35] Diego |
| ADR-003-DEC-06 | `docs-old/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | Replay exige ADMIN e registra quem fez | TRANSCRICAO | [09:36] Sofia |
| ADR-003-ALT-01 | `docs-old/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Alternativa | Retry indefinido, descartado | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-02 | `docs-old/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Alternativa | 3 tentativas, descartado | TRANSCRICAO | [09:16] Bruno; [09:16] Diego |
| ADR-003-ALT-03 | `docs-old/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Alternativa | Marcar `failed` na própria outbox, descartado | TRANSCRICAO | [09:18] Diego |
| ADR-003-CON-01 | `docs-old/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Trade-off | Janela de ~15h considerada aceitável | TRANSCRICAO | [09:17] Marcos |
| ADR-003-CON-02 | `docs-old/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Trade-off | Sem alerta por e-mail nesta fase | TRANSCRICAO | [09:37] Larissa |
| ADR-004 | `docs-old/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | HMAC-SHA256 sobre o corpo no `X-Signature` | TRANSCRICAO | [09:20] Sofia; [09:22] Sofia |
| ADR-004-DEC-02 | `docs-old/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Secret única por endpoint | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DEC-03 | `docs-old/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Configuração guarda url, secret, customer_id e estado ativo | TRANSCRICAO | [09:21] Bruno |
| ADR-004-DEC-04 | `docs-old/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Secret gerada pelo sistema na criação | TRANSCRICAO | [09:31] Marcos |
| ADR-004-DEC-05 | `docs-old/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Rotação com período de 24h | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DEC-06 | `docs-old/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Restrição | HTTPS obrigatório via schema Zod | TRANSCRICAO | [09:23] Sofia |
| ADR-004-DEC-07 | `docs-old/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Restrição | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| ADR-004-CTX-01 | `docs-old/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Contexto | O logger mascara authorization, password e token, mas não secret | CODIGO | src/shared/logger/index.ts |
| ADR-004-CTX-02 | `docs-old/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Contexto | Histórico de cliente que vazou secret em log | TRANSCRICAO | [09:22] Diego |
| ADR-004-ALT-01 | `docs-old/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Alternativa | Secret global, descartada | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CON-01 | `docs-old/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | [ESCOLHA] Secret precisa ser recuperável; proteção em repouso fica para a revisão | TRANSCRICAO | [09:46] Sofia |
| ADR-005 | `docs-old/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | Garantia at-least-once | TRANSCRICAO | [09:24] Diego; [09:26] Larissa |
| ADR-005-DEC-02 | `docs-old/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | UUID no `X-Event-Id`, gerado na entrada da outbox | TRANSCRICAO | [09:25] Diego |
| ADR-005-DEC-03 | `docs-old/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | `X-Webhook-Id` identifica o cadastro | TRANSCRICAO | [09:44] Sofia; [09:45] Diego |
| ADR-005-DEC-04 | `docs-old/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | `X-Timestamp` para detectar replay | TRANSCRICAO | [09:44] Diego |
| ADR-005-DEC-05 | `docs-old/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | Documentação destacada no portal | TRANSCRICAO | [09:26] Marcos |
| ADR-005-ALT-01 | `docs-old/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa | Exactly-once, descartado | TRANSCRICAO | [09:25] Diego |
| ADR-005-ALT-02 | `docs-old/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa | [ESCOLHA] At-most-once (alternativa plausível), descartado por perder eventos | TRANSCRICAO | [09:02] Marcos |
| ADR-005-CON-01 | `docs-old/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Trade-off | Responsabilidade de deduplicar fica com o cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-006 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Reuso máximo: AppError, Pino, error middleware, módulos e Zod | TRANSCRICAO | [09:30] Larissa |
| ADR-006-DEC-02 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Módulo `src/modules/webhooks` com a estrutura padrão (a criar) | TRANSCRICAO | [09:27] Bruno |
| ADR-006-DEC-03 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Prefixo `WEBHOOK_` nos códigos de erro | TRANSCRICAO | [09:29] Larissa; [09:28] Bruno |
| ADR-006-DEC-04 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Error middleware sem alteração | TRANSCRICAO | [09:29] Bruno |
| ADR-006-DEC-05 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Logger Pino, sem biblioteca nova | TRANSCRICAO | [09:29] Bruno |
| ADR-006-DEC-06 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | `requireRole('ADMIN')` no replay | TRANSCRICAO | [09:36] Larissa |
| ADR-006-DEC-07 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | `publishWebhookEvent(tx, ...)` em vez de injetar repository | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| ADR-006-CTX-01 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Classe base `AppError` com `statusCode` e `errorCode` | CODIGO | src/shared/errors/app-error.ts |
| ADR-006-CTX-02 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Subclasses `InvalidStatusTransitionError` e `InsufficientStockError` | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006-CTX-03 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Error middleware trata AppError, Zod e Prisma | CODIGO | src/middlewares/error.middleware.ts |
| ADR-006-CTX-04 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Uso real de `requireRole('ADMIN')` | CODIGO | src/modules/users/user.routes.ts |
| ADR-006-CTX-05 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Composição de módulos em `buildControllers` | CODIGO | src/app.ts |
| ADR-006-ALT-01 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa | Infraestrutura própria para o módulo, descartada | TRANSCRICAO | [09:29] Bruno |
| ADR-006-ALT-02 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa | Injetar `WebhookRepository` no `OrderService`, descartado | TRANSCRICAO | [09:41] Diego |
| ADR-006-CON-01 | `docs-old/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Trade-off | `NotFoundError` tem código fixo, então `WEBHOOK_NOT_FOUND` exige subclasse | CODIGO | src/shared/errors/http-errors.ts |
| ADR-007 | `docs-old/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md` | Decisão | Payload em snapshot na inserção | TRANSCRICAO | [09:52] Larissa; [09:52] Diego |
| ADR-007-DEC-02 | `docs-old/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md` | Decisão | Payload enxuto, sem itens | TRANSCRICAO | [09:43] Diego; [09:44] Bruno |
| ADR-007-DEC-03 | `docs-old/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md` | Restrição | Limite de 64 KB, com erro | TRANSCRICAO | [09:24] Diego; [09:24] Larissa |
| ADR-007-DEC-04 | `docs-old/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md` | Decisão | Filtro por status na inserção da outbox | TRANSCRICAO | [09:34] Bruno; [09:34] Diego |
| ADR-007-DEC-05 | `docs-old/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md` | Decisão | [ESCOLHA] Uma linha por par (evento, webhook) com o mesmo `event_id` | TRANSCRICAO | [09:44] Sofia; [09:34] Bruno |
| ADR-007-CTX-01 | `docs-old/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md` | Contexto | Enum `OrderStatus` define o vocabulário do filtro | CODIGO | prisma/schema.prisma |
| ADR-007-ALT-01 | `docs-old/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md` | Alternativa | Guardar só o `order_id` e renderizar no envio, descartado | TRANSCRICAO | [09:51] Bruno; [09:52] Larissa |
| ADR-007-ALT-02 | `docs-old/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md` | Alternativa | Filtrar no envio, descartado | TRANSCRICAO | [09:34] Diego |
| ADR-007-ALT-03 | `docs-old/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md` | Alternativa | Itens do pedido no payload, descartado | TRANSCRICAO | [09:43] Diego |

## FDD (`docs-old/FDD.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| FDD-OBJ-01 | `docs-old/FDD.md` | Requisito Não Funcional | Evento gravado na mesma transação; falha desfaz a mudança | TRANSCRICAO | [09:40] Bruno |
| FDD-OBJ-02 | `docs-old/FDD.md` | Requisito Não Funcional | Primeira tentativa em menos de 10s | TRANSCRICAO | [09:02] Marcos |
| FDD-OBJ-03 | `docs-old/FDD.md` | Requisito Não Funcional | [ESCOLHA] Isolamento entre endpoints | TRANSCRICAO | [09:42] Diego |
| FDD-OBJ-04 | `docs-old/FDD.md` | Requisito Não Funcional | Todo evento termina DELIVERED ou na DLQ | TRANSCRICAO | [09:15] Diego |
| FDD-OBJ-05 | `docs-old/FDD.md` | Requisito Não Funcional | Entrega assinada e deduplicável | TRANSCRICAO | [09:22] Sofia; [09:25] Diego |
| FDD-OBJ-06 | `docs-old/FDD.md` | Restrição | Sem dependência nova | TRANSCRICAO | [09:29] Bruno |
| FDD-EXC-01 | `docs-old/FDD.md` | Fora de escopo | [ESCOLHA] `OrderService.create` não gera evento | CODIGO | src/modules/orders/order.service.ts |
| FDD-EXC-02 | `docs-old/FDD.md` | Fora de escopo | Sem replay automático nem em lote | TRANSCRICAO | [09:18] Diego |
| FDD-EXC-03 | `docs-old/FDD.md` | Fora de escopo | [ESCOLHA] Sem endpoint de listagem da DLQ; só o replay foi definido | TRANSCRICAO | [09:35] Diego |
| FDD-DADOS-01 | `docs-old/FDD.md` | Modelo de dados | Status da outbox: PENDING, PROCESSING, DELIVERED, FAILED | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-02 | `docs-old/FDD.md` | Modelo de dados | Convenção UUID `Char(36)`, `@@map` e `@@index` | CODIGO | prisma/schema.prisma |
| FDD-DADOS-03 | `docs-old/FDD.md` | Modelo de dados | `webhook_endpoints`: url, secret, customer_id e active | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-04 | `docs-old/FDD.md` | Modelo de dados | `webhook_dead_letter` com payload, motivo e failedAt | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-05 | `docs-old/FDD.md` | Modelo de dados | `webhook_deliveries` com status, resposta e duração | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-06 | `docs-old/FDD.md` | Modelo de dados | `events` como array de `OrderStatus` | TRANSCRICAO | [09:33] Marcos |
| FDD-DADOS-07 | `docs-old/FDD.md` | Modelo de dados | [ESCOLHA] Soft delete (`deletedAt`) do endpoint, proposta a validar (RFC Q9) | TRANSCRICAO | [09:33] Bruno |
| FDD-DADOS-08 | `docs-old/FDD.md` | Modelo de dados | IDs da outbox em UUID | TRANSCRICAO | [09:51] Larissa |
| FDD-FLUXO-01 | `docs-old/FDD.md` | Fluxo | `publishWebhookEvent(tx, ...)` após o insert no histórico | TRANSCRICAO | [09:41] Bruno; [09:40] Bruno |
| FDD-FLUXO-02 | `docs-old/FDD.md` | Fluxo | Worker: polling de 2s, lote, agrupamento por `webhookId` | TRANSCRICAO | [09:09] Diego; [09:08] Diego |
| FDD-FLUXO-03 | `docs-old/FDD.md` | Fluxo | Entrega: assinatura, POST, timeout de 10s, registro da tentativa | TRANSCRICAO | [09:42] Diego |
| FDD-FLUXO-04 | `docs-old/FDD.md` | Fluxo | Retry: 6 envios com 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-05 | `docs-old/FDD.md` | Fluxo | DLQ: outbox FAILED + insert em `webhook_dead_letter` | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-06 | `docs-old/FDD.md` | Fluxo | Replay: volta a PENDING, com auditoria | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| FDD-PARAM-01 | `docs-old/FDD.md` | Decisão | [ESCOLHA] `BATCH_SIZE` = 50 para o "batch pequeno" | TRANSCRICAO | [09:08] Diego |
| FDD-PARAM-02 | `docs-old/FDD.md` | Decisão | [ESCOLHA] `MAX_CONCURRENCY` = 10 com worker único | TRANSCRICAO | [09:12] Diego |
| FDD-PARAM-03 | `docs-old/FDD.md` | Decisão | [ESCOLHA] Redirects não seguidos, para preservar HTTPS | TRANSCRICAO | [09:23] Sofia |
| FDD-PARAM-04 | `docs-old/FDD.md` | Dependência | `fetch` e `crypto` nativos, porque o projeto exige Node ≥ 20 | CODIGO | package.json |
| FDD-PARAM-05 | `docs-old/FDD.md` | Resiliência | Recuperação de PROCESSING no startup (origem de duplicatas) | TRANSCRICAO | [09:24] Diego |
| FDD-REPLAY-01 | `docs-old/FDD.md` | Decisão | [ESCOLHA] Replay zera o contador de tentativas | TRANSCRICAO | [09:18] Diego |
| FDD-REPLAY-02 | `docs-old/FDD.md` | Decisão | [ESCOLHA] Replay mantém o `eventId` | TRANSCRICAO | [09:25] Diego |
| FDD-REPLAY-03 | `docs-old/FDD.md` | Decisão | Auditoria por log e `replayedById` | TRANSCRICAO | [09:36] Sofia |
| FDD-CONTRATO-01 | `docs-old/FDD.md` | Contrato | `POST /webhooks` devolve 201 com a secret gerada | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | `docs-old/FDD.md` | Contrato | `GET /webhooks?customerId=` paginado, sem secret | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | `docs-old/FDD.md` | Contrato | `PATCH /webhooks/:id` | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | `docs-old/FDD.md` | Contrato | `DELETE /webhooks/:id` devolve 204 | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | `docs-old/FDD.md` | Contrato | `POST /webhooks/:id/rotate-secret` (path é [ESCOLHA]) | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | `docs-old/FDD.md` | Contrato | `GET /webhooks/:id/deliveries` com as últimas 100 | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | `docs-old/FDD.md` | Contrato | `POST /admin/webhooks/dead-letter/:id/replay` devolve 202 e exige ADMIN | TRANSCRICAO | [09:35] Diego; [09:36] Sofia |
| FDD-CONTRATO-08 | `docs-old/FDD.md` | Contrato | Requisição outbound com 5 headers | TRANSCRICAO | [09:44] Diego; [09:44] Sofia |
| FDD-CONTRATO-09 | `docs-old/FDD.md` | Contrato | Payload `order.status_changed` com os campos definidos | TRANSCRICAO | [09:43] Diego |
| FDD-CONTRATO-10 | `docs-old/FDD.md` | Restrição | `customerId` no body ou na query, nunca do JWT | TRANSCRICAO | [09:32] Larissa |
| FDD-CONTRATO-11 | `docs-old/FDD.md` | Restrição | CRUD aceita qualquer role autenticada | TRANSCRICAO | [09:37] Sofia |
| FDD-CONTRATO-12 | `docs-old/FDD.md` | Contrato | Paginação via `paginated()` | CODIGO | src/shared/http/response.ts |
| FDD-CONTRATO-13 | `docs-old/FDD.md` | Contrato | `order_number` no formato `ORD-000123`, de `reserveOrderNumber` | CODIGO | src/modules/orders/order.service.ts |
| FDD-SIG-01 | `docs-old/FDD.md` | Decisão | HMAC calculado só sobre o corpo bruto | TRANSCRICAO | [09:22] Sofia |
| FDD-SIG-02 | `docs-old/FDD.md` | Decisão | [ESCOLHA] Duas assinaturas no `X-Signature` durante a rotação de 24h | TRANSCRICAO | [09:21] Sofia |
| FDD-ERRO-01 | `docs-old/FDD.md` | Erro | `WEBHOOK_NOT_FOUND` (404) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | `docs-old/FDD.md` | Erro | `WEBHOOK_INVALID_URL` dentro de `VALIDATION_ERROR` | TRANSCRICAO | [09:28] Bruno; [09:23] Sofia |
| FDD-ERRO-03 | `docs-old/FDD.md` | Erro | `WEBHOOK_SECRET_REQUIRED` leva à DLQ | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-04 | `docs-old/FDD.md` | Erro | [ESCOLHA] `WEBHOOK_CUSTOMER_NOT_FOUND`, `WEBHOOK_DEAD_LETTER_*` e `WEBHOOK_INACTIVE`, seguindo o prefixo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-05 | `docs-old/FDD.md` | Erro | `WEBHOOK_DELIVERY_TIMEOUT` com retry | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-06 | `docs-old/FDD.md` | Erro | `WEBHOOK_MAX_ATTEMPTS_EXCEEDED` leva à DLQ | TRANSCRICAO | [09:15] Diego |
| FDD-ERRO-07 | `docs-old/FDD.md` | Erro | `WEBHOOK_PAYLOAD_TOO_LARGE` leva direto à DLQ | TRANSCRICAO | [09:23] Sofia |
| FDD-ERRO-08 | `docs-old/FDD.md` | Erro | Formato `{ error: { code, message, details } }` | CODIGO | src/middlewares/error.middleware.ts |
| FDD-ERRO-09 | `docs-old/FDD.md` | Erro | `validate` converte ZodError em `VALIDATION_ERROR` | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-OBS-01 | `docs-old/FDD.md` | Observabilidade | Logs estruturados no Pino compartilhado | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-02 | `docs-old/FDD.md` | Observabilidade | Secret mascarada nos logs | TRANSCRICAO | [09:22] Diego |
| FDD-OBS-03 | `docs-old/FDD.md` | Observabilidade | Métrica de latência p95 abaixo de 10s | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-04 | `docs-old/FDD.md` | Observabilidade | Correlação por `requestId` e `eventId` | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-OBS-05 | `docs-old/FDD.md` | Observabilidade | Log de auditoria `webhook_dlq_replayed` | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-06 | `docs-old/FDD.md` | Restrição | Sem biblioteca de métricas ou tracing | TRANSCRICAO | [09:29] Bruno |
| FDD-RES-01 | `docs-old/FDD.md` | Resiliência | Timeout de 10s | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | `docs-old/FDD.md` | Resiliência | Backoff exponencial com 5 retentativas | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-03 | `docs-old/FDD.md` | Resiliência | Fallback é a DLQ; sem e-mail nesta fase | TRANSCRICAO | [09:37] Larissa |
| FDD-RES-04 | `docs-old/FDD.md` | Resiliência | Shutdown gracioso no padrão do servidor | CODIGO | src/server.ts |
| FDD-RES-05 | `docs-old/FDD.md` | Resiliência | Worker fora do ar acumula eventos sem perda | TRANSCRICAO | [09:06] Diego |
| FDD-INT-01 | `docs-old/FDD.md` | Integração | `changeStatus` chama `publishWebhookEvent` | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | `docs-old/FDD.md` | Integração | Máquina de estados autoriza as transições | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-03 | `docs-old/FDD.md` | Integração | Padrão `z.nativeEnum(OrderStatus)` replicado | CODIGO | src/modules/orders/order.schemas.ts |
| FDD-INT-04 | `docs-old/FDD.md` | Integração | Base `AppError` para `Webhook*Error` | CODIGO | src/shared/errors/app-error.ts |
| FDD-INT-05 | `docs-old/FDD.md` | Integração | Export das classes novas | CODIGO | src/shared/errors/index.ts |
| FDD-INT-06 | `docs-old/FDD.md` | Integração | `authenticate` e `requireRole('ADMIN')` | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-07 | `docs-old/FDD.md` | Integração | Redact de `*.secret` no logger | CODIGO | src/shared/logger/index.ts |
| FDD-INT-08 | `docs-old/FDD.md` | Integração | Rotas `/webhooks` e `/admin/webhooks` | CODIGO | src/routes/index.ts |
| FDD-INT-09 | `docs-old/FDD.md` | Integração | `buildControllers` instancia o módulo | CODIGO | src/app.ts |
| FDD-INT-10 | `docs-old/FDD.md` | Integração | Worker com `createPrismaClient()` próprio | CODIGO | src/config/database.ts |
| FDD-INT-11 | `docs-old/FDD.md` | Integração | Mesmo env validado, sem variável nova | CODIGO | src/config/env.ts |
| FDD-INT-12 | `docs-old/FDD.md` | Integração | 4 models e relação `Customer.webhooks` | CODIGO | prisma/schema.prisma |
| FDD-INT-13 | `docs-old/FDD.md` | Integração | Scripts `worker` e `worker:dev` | CODIGO | package.json |
| FDD-INT-14 | `docs-old/FDD.md` | Integração | Build já inclui `src/**/*.ts` | CODIGO | tsconfig.build.json |
| FDD-INT-15 | `docs-old/FDD.md` | Integração | Limpeza das novas tabelas nos testes | CODIGO | tests/setup.ts |
| FDD-INT-16 | `docs-old/FDD.md` | Integração | Factory `createTestWebhook` | CODIGO | tests/helpers/factories.ts |
| FDD-INT-17 | `docs-old/FDD.md` | Integração | Modelo de rota com `requireRole` | CODIGO | src/modules/users/user.routes.ts |
| FDD-DEP-01 | `docs-old/FDD.md` | Dependência | Revisão de segurança de ≥ 2 dias úteis | TRANSCRICAO | [09:46] Sofia |
| FDD-DEP-02 | `docs-old/FDD.md` | Dependência | Portal documenta HMAC e deduplicação | TRANSCRICAO | [09:26] Marcos |
| FDD-CA-01 | `docs-old/FDD.md` | Critério de aceite | Linha PENDING por endpoint elegível com o mesmo `eventId` | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-02 | `docs-old/FDD.md` | Critério de aceite | Status não assinado não gera linha | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-03 | `docs-old/FDD.md` | Critério de aceite | Falha do publisher faz rollback total | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-04 | `docs-old/FDD.md` | Critério de aceite | [ESCOLHA] `POST /orders` não gera evento | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-05 | `docs-old/FDD.md` | Critério de aceite | Entrega em até 10s | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-06 | `docs-old/FDD.md` | Critério de aceite | [ESCOLHA] Endpoint travado não atrasa outro | TRANSCRICAO | [09:42] Diego |
| FDD-CA-07 | `docs-old/FDD.md` | Critério de aceite | 6 envios com backoff e depois DLQ | TRANSCRICAO | [09:17] Diego |
| FDD-CA-08 | `docs-old/FDD.md` | Critério de aceite | HMAC confere e há dupla assinatura na rotação | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-09 | `docs-old/FDD.md` | Critério de aceite | URL `http` gera 400 | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-10 | `docs-old/FDD.md` | Critério de aceite | Secret ausente da listagem e dos logs | TRANSCRICAO | [09:22] Diego |
| FDD-CA-11 | `docs-old/FDD.md` | Critério de aceite | OPERATOR recebe 403 no replay; ADMIN recebe 202 | TRANSCRICAO | [09:36] Sofia |
| FDD-CA-12 | `docs-old/FDD.md` | Critério de aceite | Histórico com no máximo 100 itens | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-13 | `docs-old/FDD.md` | Critério de aceite | Mais de 64 KB vai direto para a DLQ | TRANSCRICAO | [09:24] Diego |
| FDD-CA-14 | `docs-old/FDD.md` | Critério de aceite | PROCESSING volta a PENDING no restart | TRANSCRICAO | [09:24] Diego |
| FDD-CA-15 | `docs-old/FDD.md` | Critério de aceite | Suíte de testes existente continua passando | CODIGO | tests/orders.test.ts |
| FDD-RISK-01 | `docs-old/FDD.md` | Risco | Endpoint lento atrasa os outros | TRANSCRICAO | [09:42] Diego |
| FDD-RISK-02 | `docs-old/FDD.md` | Risco | Entregas duplicadas | TRANSCRICAO | [09:25] Diego |
| FDD-RISK-03 | `docs-old/FDD.md` | Risco | Evento em retry chega fora de ordem | TRANSCRICAO | [09:12] Diego |
| FDD-RISK-04 | `docs-old/FDD.md` | Risco | Secret vaza por log | TRANSCRICAO | [09:22] Diego |
| FDD-RISK-05 | `docs-old/FDD.md` | Risco | Secret em texto no banco | TRANSCRICAO | [09:46] Sofia |
| FDD-RISK-06 | `docs-old/FDD.md` | Risco | Outbox e histórico crescem sem limite | TRANSCRICAO | [09:08] Diego |
| FDD-RISK-07 | `docs-old/FDD.md` | Risco | Worker parado sem ninguém perceber | TRANSCRICAO | [09:11] Diego |
| FDD-RISK-08 | `docs-old/FDD.md` | Risco | Publisher deixa a transação mais lenta | TRANSCRICAO | [09:04] Bruno |
| FDD-RISK-09 | `docs-old/FDD.md` | Risco | [ESCOLHA] SSRF, encaminhado para a revisão de segurança | TRANSCRICAO | [09:46] Sofia |

---

## Estatísticas

| Indicador | Valor |
| --- | --- |
| Total de linhas | 325 |
| Fonte `TRANSCRICAO` | 275 (84.6%) |
| Fonte `CODIGO` | 50 (15.4%) |
| Linhas marcadas `[ESCOLHA]` | 30 (9.2%) |
| IDs explícitos de PRD e FDD (FR, NFR, AC, CONTRATO, FLUXO, CA, OBJ) com linha no tracker | 73 de 73 (100%) |

| Documento | Linhas |
| --- | --- |
| docs-old/PRD.md | 91 |
| docs-old/RFC.md | 46 |
| ADRs (7 arquivos) | 79 |
| docs-old/FDD.md | 109 |

**Validação automática:**
- Todo par `[hh:mm] Nome` da coluna Localização existe literalmente em `TRANSCRICAO.md`.
- Todo caminho com Fonte `CODIGO` existe no repositório.
- Não há IDs duplicados.
