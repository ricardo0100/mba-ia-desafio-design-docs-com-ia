# Tracker de Rastreabilidade

Mapeia cada item registrado no pacote de documentação à sua origem: a [transcrição da reunião](../TRANSCRICAO.md) (`TRANSCRICAO`) ou o código existente (`CODIGO`). Serve para conferir que nada foi inventado e que cada decisão, requisito ou restrição pode ser verificado na fonte.

## Convenções

- **Localização** traz uma única referência por linha, a fala ou o arquivo principal que sustenta o item. Os documentos citam as demais falas relacionadas no próprio texto.
- Para `TRANSCRICAO`, o formato é `[hh:mm] Nome`, exatamente como aparece em `TRANSCRICAO.md`. Para `CODIGO`, é o caminho de um arquivo que existe no repositório.
- Itens **identificados na revisão** (riscos e questões que a reunião não discutiu, como o bloqueio por cliente lento) apontam para a fala que estabelece a premissa de onde o problema decorre.
- Arquivos marcados como **(novo)** nos documentos ainda não existem e por isso nunca aparecem como Localização; a linha aponta para a fala que os definiu ou para o arquivo existente em que se baseiam.
- Toda Localização foi validada automaticamente: cada `[hh:mm] Nome` existe na transcrição e cada caminho existe no repositório.

## Resumo

| Documento | Linhas |
| --- | --- |
| `docs/PRD.md` | 93 |
| `docs/RFC.md` | 40 |
| `docs/FDD.md` | 118 |
| `docs/adrs/ADR-001-outbox-no-mysql.md` | 9 |
| `docs/adrs/ADR-002-worker-separado-em-polling.md` | 9 |
| `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | 11 |
| `docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md` | 5 |
| `docs/adrs/ADR-005-autenticacao-hmac-sha256-por-endpoint.md` | 6 |
| `docs/adrs/ADR-006-contrato-http-do-webhook.md` | 6 |
| `docs/adrs/ADR-007-reuso-dos-padroes-do-projeto.md` | 8 |
| **Total** | **305** (`TRANSCRICAO`: 260, 85%; `CODIGO`: 45) |

## Rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | `docs/PRD.md` | Contexto | Pedido formal de Atlas Comercial, MaxDistribuição e Nova Cargo | `TRANSCRICAO` | `[09:00] Marcos` |
| PRD-CTX-02 | `docs/PRD.md` | Contexto | Risco de a Atlas migrar para concorrente | `TRANSCRICAO` | `[09:00] Marcos` |
| PRD-CTX-03 | `docs/PRD.md` | Contexto | Clientes não querem atualizar manualmente; <10s é tempo real | `TRANSCRICAO` | `[09:02] Marcos` |
| PRD-PUB-01 | `docs/PRD.md` | Contexto | Usuários que representam o cliente gerenciam webhooks pela API | `TRANSCRICAO` | `[09:32] Marcos` |
| PRD-PUB-02 | `docs/PRD.md` | Contexto | ADMIN reprocessa falhas definitivas | `TRANSCRICAO` | `[09:36] Sofia` |
| PRD-CEN-01 | `docs/PRD.md` | Cenário | Cliente escolhe só SHIPPED e DELIVERED | `TRANSCRICAO` | `[09:33] Marcos` |
| PRD-CEN-02 | `docs/PRD.md` | Cenário | Cliente em manutenção de 2h recebe após retentativas | `TRANSCRICAO` | `[09:16] Diego` |
| PRD-CEN-03 | `docs/PRD.md` | Cenário | Cliente deduplica notificação repetida | `TRANSCRICAO` | `[09:25] Diego` |
| PRD-CEN-04 | `docs/PRD.md` | Cenário | Cliente vaza secret e rotaciona | `TRANSCRICAO` | `[09:22] Diego` |
| PRD-CEN-05 | `docs/PRD.md` | Cenário | Cliente fora por mais de 15h; ADMIN reprocessa | `TRANSCRICAO` | `[09:17] Marcos` |
| PRD-CEN-06 | `docs/PRD.md` | Cenário | Cliente consulta histórico de entregas | `TRANSCRICAO` | `[09:34] Marcos` |
| PRD-CEN-07 | `docs/PRD.md` | Cenário | Cliente com vários endpoints identifica o cadastro | `TRANSCRICAO` | `[09:44] Sofia` |
| PRD-OBJ-01 | `docs/PRD.md` | Métrica | Latência mudança→entrega < 10 segundos | `TRANSCRICAO` | `[09:02] Marcos` |
| PRD-OBJ-02 | `docs/PRD.md` | Métrica | 3 de 3 clientes solicitantes integrados | `TRANSCRICAO` | `[09:00] Marcos` |
| PRD-OBJ-03 | `docs/PRD.md` | Métrica | 0 mudanças de status sem evento | `TRANSCRICAO` | `[09:40] Bruno` |
| PRD-OBJ-04 | `docs/PRD.md` | Métrica | Janela de retentativa de ~15 horas | `TRANSCRICAO` | `[09:17] Diego` |
| PRD-OBJ-05 | `docs/PRD.md` | Métrica | Entrega em 3 sprints com revisão de segurança | `TRANSCRICAO` | `[09:47] Larissa` |
| PRD-OBJ-06 | `docs/PRD.md` | Métrica | Indicadores de acompanhamento sem meta (insumo para email e rate limiting) | `TRANSCRICAO` | `[09:37] Larissa` |
| PRD-OUT-01 | `docs/PRD.md` | Fora de Escopo | Aviso por email em falhas repetidas | `TRANSCRICAO` | `[09:37] Larissa` |
| PRD-OUT-02 | `docs/PRD.md` | Fora de Escopo | Painel visual para o cliente | `TRANSCRICAO` | `[09:40] Larissa` |
| PRD-OUT-03 | `docs/PRD.md` | Fora de Escopo | Rate limiting de saída | `TRANSCRICAO` | `[09:39] Larissa` |
| PRD-OUT-04 | `docs/PRD.md` | Fora de Escopo | Webhooks de entrada | `TRANSCRICAO` | `[09:02] Marcos` |
| PRD-OUT-05 | `docs/PRD.md` | Fora de Escopo | Garantia de ordem global | `TRANSCRICAO` | `[09:14] Marcos` |
| PRD-OUT-06 | `docs/PRD.md` | Fora de Escopo | Exactly-once | `TRANSCRICAO` | `[09:25] Diego` |
| PRD-OUT-07 | `docs/PRD.md` | Fora de Escopo | Múltiplos workers | `TRANSCRICAO` | `[09:13] Diego` |
| PRD-OUT-08 | `docs/PRD.md` | Fora de Escopo | Arquivamento de notificações entregues | `TRANSCRICAO` | `[09:08] Diego` |
| PRD-OUT-09 | `docs/PRD.md` | Fora de Escopo | Itens do pedido na notificação | `TRANSCRICAO` | `[09:43] Diego` |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Notificar webhooks interessados quando o status muda | `TRANSCRICAO` | `[09:00] Marcos` |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook com customer (body/path), URL e status | `TRANSCRICAO` | `[09:31] Marcos` |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Secret gerada pela plataforma e devolvida no cadastro | `TRANSCRICAO` | `[09:31] Marcos` |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Listar webhooks de um customer | `TRANSCRICAO` | `[09:33] Bruno` |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Editar webhook (URL, status, ativo) | `TRANSCRICAO` | `[09:33] Bruno` |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Remover webhook | `TRANSCRICAO` | `[09:33] Bruno` |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Filtro por status; sem interessado nada é gerado | `TRANSCRICAO` | `[09:34] Bruno` |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Rotação de secret com 24h de convivência | `TRANSCRICAO` | `[09:21] Sofia` |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Histórico das últimas entregas | `TRANSCRICAO` | `[09:34] Marcos` |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Retentativas automáticas 1m/5m/30m/2h/12h | `TRANSCRICAO` | `[09:17] Larissa` |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Fila de falhas definitivas com payload, motivo e momento | `TRANSCRICAO` | `[09:18] Diego` |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Reprocessamento manual por ADMIN com registro de quem fez | `TRANSCRICAO` | `[09:36] Sofia` |
| PRD-FR-13 | `docs/PRD.md` | Requisito Funcional | Notificação assinada para verificar origem e integridade | `TRANSCRICAO` | `[09:19] Sofia` |
| PRD-FR-14 | `docs/PRD.md` | Requisito Funcional | Identificador de evento, de webhook e momento do envio | `TRANSCRICAO` | `[09:25] Diego` |
| PRD-FR-15 | `docs/PRD.md` | Requisito Funcional | Payload com dados básicos do pedido, sem itens | `TRANSCRICAO` | `[09:43] Diego` |
| PRD-FR-16 | `docs/PRD.md` | Requisito Funcional | Notificação reflete o pedido no momento da mudança | `TRANSCRICAO` | `[09:52] Larissa` |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | Latência < 10s; até 2s de espera do worker | `TRANSCRICAO` | `[09:10] Larissa` |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Consistência: sem mudança sem notificação | `TRANSCRICAO` | `[09:06] Diego` |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Isolamento: clientes lentos não travam mudanças de status | `TRANSCRICAO` | `[09:04] Bruno` |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | Envio continua quando a API reinicia | `TRANSCRICAO` | `[09:11] Diego` |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | Entrega at-least-once | `TRANSCRICAO` | `[09:26] Larissa` |
| PRD-NFR-06 | `docs/PRD.md` | Requisito Não Funcional | Ordem só por pedido e com um único worker | `TRANSCRICAO` | `[09:13] Larissa` |
| PRD-NFR-07 | `docs/PRD.md` | Requisito Não Funcional | URL obrigatoriamente https | `TRANSCRICAO` | `[09:23] Sofia` |
| PRD-NFR-08 | `docs/PRD.md` | Requisito Não Funcional | Secret por endpoint | `TRANSCRICAO` | `[09:21] Sofia` |
| PRD-NFR-09 | `docs/PRD.md` | Requisito Não Funcional | Limite de 64KB, erro sem truncar | `TRANSCRICAO` | `[09:24] Larissa` |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | Timeout de 10s | `TRANSCRICAO` | `[09:42] Diego` |
| PRD-NFR-11 | `docs/PRD.md` | Requisito Não Funcional | CRUD para qualquer autenticado; replay só ADMIN | `TRANSCRICAO` | `[09:37] Sofia` |
| PRD-NFR-12 | `docs/PRD.md` | Requisito Não Funcional | Auditoria do reprocessamento | `TRANSCRICAO` | `[09:36] Sofia` |
| PRD-NFR-13 | `docs/PRD.md` | Requisito Não Funcional | Sem infraestrutura nova | `TRANSCRICAO` | `[09:07] Diego` |
| PRD-NFR-14 | `docs/PRD.md` | Requisito Não Funcional | Padrões do projeto e prefixo WEBHOOK_ | `TRANSCRICAO` | `[09:30] Larissa` |
| PRD-DEC-01 | `docs/PRD.md` | Trade-off | Outbox no MySQL (consistência x carga na transação) | `TRANSCRICAO` | `[09:08] Larissa` |
| PRD-DEC-02 | `docs/PRD.md` | Trade-off | Worker separado em polling 2s (atraso x simplicidade) | `TRANSCRICAO` | `[09:10] Larissa` |
| PRD-DEC-03 | `docs/PRD.md` | Trade-off | Retry ~15h e DLQ manual (atraso x tolerância) | `TRANSCRICAO` | `[09:17] Larissa` |
| PRD-DEC-04 | `docs/PRD.md` | Trade-off | At-least-once (cliente deduplica x simplicidade) | `TRANSCRICAO` | `[09:25] Diego` |
| PRD-DEC-05 | `docs/PRD.md` | Trade-off | HMAC com secret por endpoint e rotação | `TRANSCRICAO` | `[09:22] Sofia` |
| PRD-DEC-06 | `docs/PRD.md` | Trade-off | Payload enxuto e timeout 10s | `TRANSCRICAO` | `[09:43] Diego` |
| PRD-DEC-07 | `docs/PRD.md` | Trade-off | Reuso dos padrões do projeto | `TRANSCRICAO` | `[09:30] Larissa` |
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Revisão de segurança de Sofia (2 dias úteis antes do deploy) | `TRANSCRICAO` | `[09:46] Sofia` |
| PRD-DEP-02 | `docs/PRD.md` | Dependência | Documentação no portal de desenvolvedor por Marcos | `TRANSCRICAO` | `[09:40] Marcos` |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Marcos confirma prazo e comunica os clientes | `TRANSCRICAO` | `[09:47] Marcos` |
| PRD-DEP-04 | `docs/PRD.md` | Dependência | Sessão de revisão do design antes de codar | `TRANSCRICAO` | `[09:50] Larissa` |
| PRD-DEP-05 | `docs/PRD.md` | Dependência | Mudança de status existente em changeStatus | `CODIGO` | `src/modules/orders/order.service.ts` |
| PRD-RISK-01 | `docs/PRD.md` | Risco | Prazo até fim de novembro (estimativa no chute) | `TRANSCRICAO` | `[09:46] Larissa` |
| PRD-RISK-02 | `docs/PRD.md` | Risco | Cliente lento atrasa todos | `TRANSCRICAO` | `[09:42] Diego` |
| PRD-RISK-03 | `docs/PRD.md` | Risco | Cliente não deduplica | `TRANSCRICAO` | `[09:25] Sofia` |
| PRD-RISK-04 | `docs/PRD.md` | Risco | Vazamento de secret | `TRANSCRICAO` | `[09:22] Diego` |
| PRD-RISK-05 | `docs/PRD.md` | Risco | Volume alto por cliente sem rate limiting | `TRANSCRICAO` | `[09:38] Diego` |
| PRD-RISK-06 | `docs/PRD.md` | Risco | Notificações fora de ordem em retentativa | `TRANSCRICAO` | `[09:12] Diego` |
| PRD-RISK-07 | `docs/PRD.md` | Risco | Cliente fora por mais de ~15h vai para a DLQ | `TRANSCRICAO` | `[09:17] Marcos` |
| PRD-AC-01 | `docs/PRD.md` | Critério de Aceite | Notificação em <10s para webhook interessado | `TRANSCRICAO` | `[09:02] Marcos` |
| PRD-AC-02 | `docs/PRD.md` | Critério de Aceite | Sem notificação para status não escolhido | `TRANSCRICAO` | `[09:34] Bruno` |
| PRD-AC-03 | `docs/PRD.md` | Critério de Aceite | Secret no cadastro; http recusado | `TRANSCRICAO` | `[09:23] Sofia` |
| PRD-AC-04 | `docs/PRD.md` | Critério de Aceite | Listar, editar e remover webhooks | `TRANSCRICAO` | `[09:33] Bruno` |
| PRD-AC-05 | `docs/PRD.md` | Critério de Aceite | Secret anterior aceita por 24h | `TRANSCRICAO` | `[09:21] Sofia` |
| PRD-AC-06 | `docs/PRD.md` | Critério de Aceite | Retentativas e fila de falhas | `TRANSCRICAO` | `[09:17] Larissa` |
| PRD-AC-07 | `docs/PRD.md` | Critério de Aceite | Reprocessamento ADMIN com registro; não ADMIN negado | `TRANSCRICAO` | `[09:36] Larissa` |
| PRD-AC-08 | `docs/PRD.md` | Critério de Aceite | Cliente valida assinatura e identifica evento e webhook | `TRANSCRICAO` | `[09:44] Diego` |
| PRD-AC-09 | `docs/PRD.md` | Critério de Aceite | Histórico com sucesso, payload, resposta e tempo | `TRANSCRICAO` | `[09:34] Marcos` |
| PRD-AC-10 | `docs/PRD.md` | Critério de Aceite | Falha na notificação desfaz a mudança de status | `TRANSCRICAO` | `[09:40] Bruno` |
| PRD-AC-11 | `docs/PRD.md` | Critério de Aceite | Reinício da API não interrompe o envio | `TRANSCRICAO` | `[09:11] Diego` |
| PRD-AC-12 | `docs/PRD.md` | Critério de Aceite | Revisão de segurança e portal antes da liberação | `TRANSCRICAO` | `[09:46] Sofia` |
| PRD-TEST-01 | `docs/PRD.md` | Estratégia de Teste | Testes de integração da API com Vitest + Supertest | `CODIGO` | `vitest.config.ts` |
| PRD-TEST-02 | `docs/PRD.md` | Estratégia de Teste | Novos casos ao lado dos testes de pedidos | `CODIGO` | `tests/orders.test.ts` |
| PRD-TEST-03 | `docs/PRD.md` | Estratégia de Teste | Revisão de código de segurança por Sofia | `TRANSCRICAO` | `[09:46] Sofia` |
| PRD-TEST-04 | `docs/PRD.md` | Estratégia de Teste | Revisão de design com Larissa, Bruno e Diego | `TRANSCRICAO` | `[09:50] Larissa` |
| PRD-TEST-05 | `docs/PRD.md` | Estratégia de Teste | Validação com clientes acompanhada por Marcos | `TRANSCRICAO` | `[09:49] Marcos` |
| RFC-CTX-01 | `docs/RFC.md` | Contexto | Três clientes B2B pedem notificação; hoje fazem polling em GET /orders | `TRANSCRICAO` | `[09:00] Marcos` |
| RFC-CTX-02 | `docs/RFC.md` | Requisito Não Funcional | Tempo real = abaixo de 10 segundos | `TRANSCRICAO` | `[09:02] Marcos` |
| RFC-CTX-03 | `docs/RFC.md` | Restrição | Somente webhooks de saída | `TRANSCRICAO` | `[09:02] Marcos` |
| RFC-CTX-04 | `docs/RFC.md` | Contexto | Transação de mudança de status já é pesada | `TRANSCRICAO` | `[09:04] Bruno` |
| RFC-CTX-05 | `docs/RFC.md` | Contexto | OMS sem eventos/filas; changeStatus valida transição, estoque e histórico | `CODIGO` | `src/modules/orders/order.service.ts` |
| RFC-PROP-01 | `docs/RFC.md` | Decisão | Publicação do evento via função que recebe tx, com filtro e snapshot | `TRANSCRICAO` | `[09:41] Bruno` |
| RFC-PROP-02 | `docs/RFC.md` | Decisão | Worker separado, polling 2s, instância única | `TRANSCRICAO` | `[09:09] Diego` |
| RFC-PROP-03 | `docs/RFC.md` | Decisão | Retry 1m/5m/30m/2h/12h e DLQ com replay ADMIN | `TRANSCRICAO` | `[09:17] Larissa` |
| RFC-PROP-04 | `docs/RFC.md` | Decisão | At-least-once com X-Event-Id | `TRANSCRICAO` | `[09:26] Larissa` |
| RFC-PROP-05 | `docs/RFC.md` | Decisão | HMAC-SHA256, secret por endpoint, rotação 24h | `TRANSCRICAO` | `[09:22] Sofia` |
| RFC-PROP-06 | `docs/RFC.md` | Decisão | Contrato HTTP: payload enxuto, headers, timeout 10s | `TRANSCRICAO` | `[09:43] Diego` |
| RFC-PROP-07 | `docs/RFC.md` | Decisão | Módulo src/modules/webhooks (novo) com reuso dos padrões | `TRANSCRICAO` | `[09:30] Larissa` |
| RFC-PROP-08 | `docs/RFC.md` | Restrição | customer_id vem no body/path, não do JWT | `TRANSCRICAO` | `[09:32] Larissa` |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa Descartada | Disparo síncrono dentro de changeStatus | `TRANSCRICAO` | `[09:06] Diego` |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa Descartada | Redis Streams ou outro broker | `TRANSCRICAO` | `[09:07] Larissa` |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa Descartada | Trigger de banco para acordar o worker | `TRANSCRICAO` | `[09:09] Diego` |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa Descartada | Worker dentro do processo da API | `TRANSCRICAO` | `[09:11] Diego` |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa Descartada | 3 tentativas ou retry indefinido | `TRANSCRICAO` | `[09:16] Diego` |
| RFC-ALT-06 | `docs/RFC.md` | Alternativa Descartada | Exactly-once | `TRANSCRICAO` | `[09:25] Diego` |
| RFC-ALT-07 | `docs/RFC.md` | Alternativa Descartada | Secret global da plataforma | `TRANSCRICAO` | `[09:21] Sofia` |
| RFC-ALT-08 | `docs/RFC.md` | Alternativa Descartada | Guardar só order_id e renderizar no envio | `TRANSCRICAO` | `[09:52] Larissa` |
| RFC-Q-01 | `docs/RFC.md` | Questão em Aberto | Rate limiting de saída por cliente (observar e decidir depois) | `TRANSCRICAO` | `[09:39] Larissa` |
| RFC-Q-02 | `docs/RFC.md` | Questão em Aberto | Aviso por email em falhas repetidas (próxima fase) | `TRANSCRICAO` | `[09:37] Larissa` |
| RFC-Q-03 | `docs/RFC.md` | Questão em Aberto | Escalar para múltiplos workers | `TRANSCRICAO` | `[09:13] Diego` |
| RFC-Q-04 | `docs/RFC.md` | Questão em Aberto | Endurecer autorização do CRUD de webhooks | `TRANSCRICAO` | `[09:37] Sofia` |
| RFC-Q-05 | `docs/RFC.md` | Questão em Aberto | Arquivamento de eventos entregues | `TRANSCRICAO` | `[09:08] Diego` |
| RFC-Q-06 | `docs/RFC.md` | Questão em Aberto | Cliente lento bloqueando o worker: envio sequencial ou paralelo | `TRANSCRICAO` | `[09:42] Diego` |
| RFC-Q-07 | `docs/RFC.md` | Questão em Aberto | Ordem por pedido durante retry | `TRANSCRICAO` | `[09:13] Larissa` |
| RFC-Q-08 | `docs/RFC.md` | Questão em Aberto | Contagem de tentativas (1 + 5 retries = 6 chamadas) | `TRANSCRICAO` | `[09:17] Diego` |
| RFC-Q-09 | `docs/RFC.md` | Questão em Aberto | X-Event-Id no replay: original ou novo | `TRANSCRICAO` | `[09:18] Diego` |
| RFC-Q-10 | `docs/RFC.md` | Questão em Aberto | Armazenamento e geração da secret; expiração após 24h | `TRANSCRICAO` | `[09:46] Sofia` |
| RFC-Q-11 | `docs/RFC.md` | Questão em Aberto | Persistência do histórico de entregas e nome da tabela de configuração | `TRANSCRICAO` | `[09:34] Marcos` |
| RFC-Q-12 | `docs/RFC.md` | Questão em Aberto | Versionamento do payload e do event_type | `TRANSCRICAO` | `[09:40] Marcos` |
| RFC-IMP-01 | `docs/RFC.md` | Trade-off | changeStatus passa a gravar na outbox; falha faz rollback | `TRANSCRICAO` | `[09:40] Bruno` |
| RFC-IMP-02 | `docs/RFC.md` | Restrição | Segundo processo no mesmo banco; mais de uma instância quebra a ordem | `TRANSCRICAO` | `[09:12] Diego` |
| RFC-IMP-03 | `docs/RFC.md` | Dependência | Contrato documentado por Marcos no portal de desenvolvedor | `TRANSCRICAO` | `[09:40] Marcos` |
| RFC-RSK-01 | `docs/RFC.md` | Risco | Cliente não deduplica e processa duas vezes | `TRANSCRICAO` | `[09:25] Sofia` |
| RFC-RSK-02 | `docs/RFC.md` | Risco | Vazamento de secret, já ocorrido com um cliente | `TRANSCRICAO` | `[09:22] Diego` |
| RFC-RSK-03 | `docs/RFC.md` | Risco | Prazo: Atlas quer até fim de novembro | `TRANSCRICAO` | `[09:45] Marcos` |
| RFC-RSK-04 | `docs/RFC.md` | Dependência | Estimativa de três sprints com revisão de segurança incluída | `TRANSCRICAO` | `[09:46] Larissa` |
| FDD-CTX-01 | `docs/FDD.md` | Contexto | changeStatus: transação com canTransition, estoque, update e histórico | `CODIGO` | `src/modules/orders/order.service.ts` |
| FDD-CTX-02 | `docs/FDD.md` | Contexto | Máquina de estados de pedidos (canTransition) | `CODIGO` | `src/modules/orders/order.status.ts` |
| FDD-OBJ-01 | `docs/FDD.md` | Requisito Não Funcional | Gravar evento atômico com a mudança de status | `TRANSCRICAO` | `[09:40] Bruno` |
| FDD-OBJ-02 | `docs/FDD.md` | Requisito Não Funcional | Entrega em menos de 10s em condições normais | `TRANSCRICAO` | `[09:02] Marcos` |
| FDD-OBJ-03 | `docs/FDD.md` | Requisito Não Funcional | Não bloquear a API por clientes lentos | `TRANSCRICAO` | `[09:04] Bruno` |
| FDD-OBJ-04 | `docs/FDD.md` | Requisito Não Funcional | Retentar por ~15h e preservar falhas definitivas | `TRANSCRICAO` | `[09:17] Larissa` |
| FDD-OBJ-05 | `docs/FDD.md` | Requisito Não Funcional | Cliente verifica origem e integridade | `TRANSCRICAO` | `[09:19] Sofia` |
| FDD-OBJ-06 | `docs/FDD.md` | Requisito Não Funcional | Cliente consegue deduplicar | `TRANSCRICAO` | `[09:25] Diego` |
| FDD-OBJ-07 | `docs/FDD.md` | Restrição | Sem infraestrutura nova | `TRANSCRICAO` | `[09:07] Diego` |
| FDD-DADOS-01 | `docs/FDD.md` | Decisão | Tabela de configuração com url, secret, customer e estado ativo | `TRANSCRICAO` | `[09:21] Bruno` |
| FDD-DADOS-02 | `docs/FDD.md` | Decisão | webhook_outbox com estados pendente/processando/falhou/entregue e índices status e created_at | `TRANSCRICAO` | `[09:08] Diego` |
| FDD-DADOS-03 | `docs/FDD.md` | Decisão | IDs UUID seguindo o padrão do projeto | `TRANSCRICAO` | `[09:51] Larissa` |
| FDD-DADOS-04 | `docs/FDD.md` | Restrição | Convenções do schema: UUID Char(36), @@map snake_case, createdAt/updatedAt | `CODIGO` | `prisma/schema.prisma` |
| FDD-DADOS-05 | `docs/FDD.md` | Decisão | webhook_dead_letter com payload, motivo e timestamp | `TRANSCRICAO` | `[09:18] Diego` |
| FDD-DADOS-06 | `docs/FDD.md` | Requisito Funcional | Histórico de entregas: sucesso/falha, payload, resposta, tempo | `TRANSCRICAO` | `[09:34] Marcos` |
| FDD-FLUXO-01 | `docs/FDD.md` | Decisão | Criação do evento na outbox dentro de changeStatus via publishWebhookEvent | `TRANSCRICAO` | `[09:41] Bruno` |
| FDD-FLUXO-02 | `docs/FDD.md` | Restrição | Payload acima de 64KB gera erro (desfaz a mudança de status) | `TRANSCRICAO` | `[09:23] Sofia` |
| FDD-FLUXO-03 | `docs/FDD.md` | Decisão | Worker: polling 2s, lote ordenado por createdAt, marca PROCESSING | `TRANSCRICAO` | `[09:09] Diego` |
| FDD-FLUXO-04 | `docs/FDD.md` | Decisão | Retry com sequência 1m/5m/30m/2h/12h | `TRANSCRICAO` | `[09:17] Diego` |
| FDD-FLUXO-05 | `docs/FDD.md` | Decisão | Mover para DLQ ao esgotar e replay recolocando como pendente | `TRANSCRICAO` | `[09:18] Diego` |
| FDD-FLUXO-06 | `docs/FDD.md` | Decisão | Rotação de secret com previousSecret válida por 24h | `TRANSCRICAO` | `[09:21] Sofia` |
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato | POST /api/v1/webhooks: cadastro com customerId, url, events; secret na resposta | `TRANSCRICAO` | `[09:31] Marcos` |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato | GET /api/v1/webhooks?customerId: listagem paginada | `TRANSCRICAO` | `[09:33] Bruno` |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato | PATCH /api/v1/webhooks/:id: edição de url, events, active | `TRANSCRICAO` | `[09:33] Bruno` |
| FDD-CONTRATO-04 | `docs/FDD.md` | Contrato | DELETE /api/v1/webhooks/:id: remoção (204) | `TRANSCRICAO` | `[09:33] Bruno` |
| FDD-CONTRATO-05 | `docs/FDD.md` | Contrato | POST /api/v1/webhooks/:id/secret/rotate: rotação de secret | `TRANSCRICAO` | `[09:21] Sofia` |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato | GET /api/v1/webhooks/:id/deliveries: histórico de entregas | `TRANSCRICAO` | `[09:34] Marcos` |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato | POST /api/v1/admin/webhooks/dead-letter/:id/replay (ADMIN) | `TRANSCRICAO` | `[09:35] Diego` |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato | Webhook de saída: payload event_id, event_type, timestamp, order_id, order_number, status, customer_id, total_cents | `TRANSCRICAO` | `[09:43] Diego` |
| FDD-CONTRATO-09 | `docs/FDD.md` | Contrato | Headers de saída X-Event-Id, X-Signature, X-Timestamp, Content-Type | `TRANSCRICAO` | `[09:44] Diego` |
| FDD-CONTRATO-10 | `docs/FDD.md` | Contrato | Header de saída X-Webhook-Id | `TRANSCRICAO` | `[09:44] Sofia` |
| FDD-CONTRATO-11 | `docs/FDD.md` | Restrição | Prefixo /api/v1 e composição de rotas | `CODIGO` | `src/app.ts` |
| FDD-CONTRATO-12 | `docs/FDD.md` | Restrição | Envelope de erro { error: { code, message, details } } | `CODIGO` | `src/middlewares/error.middleware.ts` |
| FDD-CONTRATO-13 | `docs/FDD.md` | Restrição | Formato de paginação { data, pagination } | `CODIGO` | `src/shared/http/response.ts` |
| FDD-CONTRATO-14 | `docs/FDD.md` | Restrição | Validação com Zod (nativeEnum OrderStatus, uuid, pageSize máx. 100) | `CODIGO` | `src/modules/orders/order.schemas.ts` |
| FDD-CONTRATO-15 | `docs/FDD.md` | Restrição | URL do webhook obrigatoriamente https (validação Zod) | `TRANSCRICAO` | `[09:23] Sofia` |
| FDD-CONTRATO-16 | `docs/FDD.md` | Restrição | CRUD para qualquer role autenticada por enquanto | `TRANSCRICAO` | `[09:37] Sofia` |
| FDD-ERRO-01 | `docs/FDD.md` | Erro | WEBHOOK_NOT_FOUND (404) | `TRANSCRICAO` | `[09:28] Bruno` |
| FDD-ERRO-02 | `docs/FDD.md` | Erro | WEBHOOK_INVALID_URL em details de VALIDATION_ERROR (400) | `TRANSCRICAO` | `[09:28] Bruno` |
| FDD-ERRO-03 | `docs/FDD.md` | Erro | WEBHOOK_CUSTOMER_NOT_FOUND (404), customerId informado no body | `TRANSCRICAO` | `[09:32] Larissa` |
| FDD-ERRO-04 | `docs/FDD.md` | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND (404) | `TRANSCRICAO` | `[09:18] Diego` |
| FDD-ERRO-05 | `docs/FDD.md` | Erro | WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED (409), derivado da auditoria | `TRANSCRICAO` | `[09:36] Sofia` |
| FDD-ERRO-06 | `docs/FDD.md` | Erro | WEBHOOK_PAYLOAD_TOO_LARGE (422) | `TRANSCRICAO` | `[09:24] Larissa` |
| FDD-ERRO-07 | `docs/FDD.md` | Erro | WEBHOOK_DELIVERY_TIMEOUT | `TRANSCRICAO` | `[09:42] Diego` |
| FDD-ERRO-08 | `docs/FDD.md` | Erro | WEBHOOK_DELIVERY_HTTP_ERROR / WEBHOOK_DELIVERY_NETWORK_ERROR | `TRANSCRICAO` | `[09:15] Diego` |
| FDD-ERRO-09 | `docs/FDD.md` | Erro | WEBHOOK_SECRET_REQUIRED | `TRANSCRICAO` | `[09:28] Bruno` |
| FDD-ERRO-10 | `docs/FDD.md` | Erro | WEBHOOK_MAX_ATTEMPTS_EXCEEDED | `TRANSCRICAO` | `[09:15] Diego` |
| FDD-ERRO-11 | `docs/FDD.md` | Restrição | NotFoundError fixa NOT_FOUND; 404 do módulo estendem AppError | `CODIGO` | `src/shared/errors/http-errors.ts` |
| FDD-ERRO-12 | `docs/FDD.md` | Restrição | validate middleware converte ZodError em VALIDATION_ERROR | `CODIGO` | `src/middlewares/validate.middleware.ts` |
| FDD-RES-01 | `docs/FDD.md` | Requisito Não Funcional | Timeout HTTP de 10s | `TRANSCRICAO` | `[09:42] Diego` |
| FDD-RES-02 | `docs/FDD.md` | Fora de Escopo | Sem fallback por email nesta fase | `TRANSCRICAO` | `[09:37] Larissa` |
| FDD-RES-03 | `docs/FDD.md` | Decisão | Cliente pode consultar GET /orders/:id como alternativa | `TRANSCRICAO` | `[09:43] Diego` |
| FDD-RES-04 | `docs/FDD.md` | Requisito Não Funcional | Worker isolado da API: reinício de um não afeta o outro | `TRANSCRICAO` | `[09:11] Diego` |
| FDD-RES-05 | `docs/FDD.md` | Restrição | Graceful shutdown com SIGINT/SIGTERM e prisma.$disconnect | `CODIGO` | `src/server.ts` |
| FDD-RES-06 | `docs/FDD.md` | Requisito Não Funcional | Idempotência no cliente por X-Event-Id (at-least-once) | `TRANSCRICAO` | `[09:24] Diego` |
| FDD-RES-07 | `docs/FDD.md` | Restrição | Parâmetros WEBHOOK_* validados com Zod no envSchema | `CODIGO` | `src/config/env.ts` |
| FDD-RES-08 | `docs/FDD.md` | Requisito Não Funcional | Limite de payload de 64KB | `TRANSCRICAO` | `[09:24] Diego` |
| FDD-OBS-01 | `docs/FDD.md` | Observabilidade | Logs estruturados com o Pino existente; nada novo de logging | `TRANSCRICAO` | `[09:29] Bruno` |
| FDD-OBS-02 | `docs/FDD.md` | Observabilidade | Redaction de secret e previousSecret nos logs | `TRANSCRICAO` | `[09:22] Diego` |
| FDD-OBS-03 | `docs/FDD.md` | Observabilidade | Log de auditoria do replay com o ADMIN | `TRANSCRICAO` | `[09:36] Sofia` |
| FDD-OBS-04 | `docs/FDD.md` | Observabilidade | Métrica de latência mudança→entrega contra a meta de 10s | `TRANSCRICAO` | `[09:02] Marcos` |
| FDD-OBS-05 | `docs/FDD.md` | Observabilidade | Métricas de tentativas, DLQ e duração de lote | `TRANSCRICAO` | `[09:15] Diego` |
| FDD-OBS-06 | `docs/FDD.md` | Observabilidade | Métricas como base para decidir rate limiting e email | `TRANSCRICAO` | `[09:39] Larissa` |
| FDD-OBS-07 | `docs/FDD.md` | Observabilidade | Correlação via X-Request-Id do request-logger | `CODIGO` | `src/middlewares/request-logger.middleware.ts` |
| FDD-INT-01 | `docs/FDD.md` | Integração | changeStatus chama publishWebhookEvent após order_status_history | `CODIGO` | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | `docs/FDD.md` | Integração | OrderController repassa req.id como correlationId | `CODIGO` | `src/modules/orders/order.controller.ts` |
| FDD-INT-03 | `docs/FDD.md` | Integração | Valores de events vêm de OrderStatus/canTransition | `CODIGO` | `src/modules/orders/order.status.ts` |
| FDD-INT-04 | `docs/FDD.md` | Integração | webhook.errors.ts (novo) estende AppError | `CODIGO` | `src/shared/errors/app-error.ts` |
| FDD-INT-05 | `docs/FDD.md` | Integração | authenticate em todas as rotas; requireRole(ADMIN) no replay | `CODIGO` | `src/middlewares/auth.middleware.ts` |
| FDD-INT-06 | `docs/FDD.md` | Integração | requireRole hoje usado só nas rotas de usuários | `CODIGO` | `src/modules/users/user.routes.ts` |
| FDD-INT-07 | `docs/FDD.md` | Integração | Logger reaproveitado; incluir secret em redactPaths | `CODIGO` | `src/shared/logger/index.ts` |
| FDD-INT-08 | `docs/FDD.md` | Integração | buildControllers instancia o módulo de webhooks | `CODIGO` | `src/app.ts` |
| FDD-INT-09 | `docs/FDD.md` | Integração | buildApiRouter monta /webhooks e /admin/webhooks | `CODIGO` | `src/routes/index.ts` |
| FDD-INT-10 | `docs/FDD.md` | Integração | Worker reusa createPrismaClient em outro processo | `CODIGO` | `src/config/database.ts` |
| FDD-INT-11 | `docs/FDD.md` | Integração | Novos modelos, enum e relação em Customer; nova migration | `CODIGO` | `prisma/schema.prisma` |
| FDD-INT-12 | `docs/FDD.md` | Integração | Scripts worker e worker:dev (novos) no padrão de start/dev | `CODIGO` | `package.json` |
| FDD-INT-13 | `docs/FDD.md` | Integração | Helpers de teste (getTestApp, createTestUser, loginAndGetToken) | `CODIGO` | `tests/helpers/factories.ts` |
| FDD-INT-14 | `docs/FDD.md` | Integração | Padrão de delete com 204 | `CODIGO` | `src/modules/customers/customer.controller.ts` |
| FDD-INT-15 | `docs/FDD.md` | Integração | Padrão NotFoundError(Customer) para customer inexistente | `CODIGO` | `src/modules/customers/customer.service.ts` |
| FDD-INT-16 | `docs/FDD.md` | Integração | order_number no formato ORD-000123 (reserveOrderNumber) | `CODIGO` | `src/modules/orders/order.service.ts` |
| FDD-CA-01 | `docs/FDD.md` | Critério de Aceite | Mudança de status gera linha PENDING por endpoint na mesma transação | `TRANSCRICAO` | `[09:40] Bruno` |
| FDD-CA-02 | `docs/FDD.md` | Critério de Aceite | Falha na outbox mantém status, histórico e estoque | `TRANSCRICAO` | `[09:41] Diego` |
| FDD-CA-03 | `docs/FDD.md` | Critério de Aceite | Sem endpoint interessado, nada é gravado | `TRANSCRICAO` | `[09:34] Bruno` |
| FDD-CA-04 | `docs/FDD.md` | Critério de Aceite | Payload não muda se o pedido for alterado depois | `TRANSCRICAO` | `[09:52] Larissa` |
| FDD-CA-05 | `docs/FDD.md` | Critério de Aceite | Entrega em até 10s com cliente respondendo 2xx | `TRANSCRICAO` | `[09:02] Marcos` |
| FDD-CA-06 | `docs/FDD.md` | Critério de Aceite | Request com os 5 headers e assinatura válida | `TRANSCRICAO` | `[09:44] Diego` |
| FDD-CA-07 | `docs/FDD.md` | Critério de Aceite | Retry na sequência definida e DLQ com motivo | `TRANSCRICAO` | `[09:17] Larissa` |
| FDD-CA-08 | `docs/FDD.md` | Critério de Aceite | URL http retorna WEBHOOK_INVALID_URL | `TRANSCRICAO` | `[09:23] Sofia` |
| FDD-CA-09 | `docs/FDD.md` | Critério de Aceite | Secret só na criação e na rotação; nunca em logs | `TRANSCRICAO` | `[09:31] Marcos` |
| FDD-CA-10 | `docs/FDD.md` | Critério de Aceite | Secret anterior aceita por 24h após rotação | `TRANSCRICAO` | `[09:21] Sofia` |
| FDD-CA-11 | `docs/FDD.md` | Critério de Aceite | Replay: 403 para OPERATOR, auditoria para ADMIN | `TRANSCRICAO` | `[09:36] Sofia` |
| FDD-CA-12 | `docs/FDD.md` | Critério de Aceite | Histórico de entregas com sucesso, payload, resposta e duração | `TRANSCRICAO` | `[09:34] Marcos` |
| FDD-CA-13 | `docs/FDD.md` | Critério de Aceite | Payload acima de 64KB não é enviado | `TRANSCRICAO` | `[09:24] Larissa` |
| FDD-CA-14 | `docs/FDD.md` | Critério de Aceite | API e worker reiniciam de forma independente | `TRANSCRICAO` | `[09:11] Diego` |
| FDD-CA-15 | `docs/FDD.md` | Critério de Aceite | Error middleware sem alteração; erros com prefixo WEBHOOK_ | `TRANSCRICAO` | `[09:29] Bruno` |
| FDD-RSK-01 | `docs/FDD.md` | Risco | Cliente lento bloqueia o worker | `TRANSCRICAO` | `[09:42] Diego` |
| FDD-RSK-02 | `docs/FDD.md` | Risco | Evento em retry fora de ordem | `TRANSCRICAO` | `[09:12] Diego` |
| FDD-RSK-03 | `docs/FDD.md` | Risco | Mais de uma instância do worker quebra a ordem | `TRANSCRICAO` | `[09:12] Diego` |
| FDD-RSK-04 | `docs/FDD.md` | Risco | Transação de changeStatus mais lenta | `TRANSCRICAO` | `[09:04] Bruno` |
| FDD-RSK-05 | `docs/FDD.md` | Risco | Secret vazada em log | `TRANSCRICAO` | `[09:22] Diego` |
| FDD-RSK-06 | `docs/FDD.md` | Risco | X-Timestamp não coberto pela assinatura | `TRANSCRICAO` | `[09:44] Diego` |
| FDD-RSK-07 | `docs/FDD.md` | Risco | Cliente não deduplica | `TRANSCRICAO` | `[09:25] Sofia` |
| FDD-RSK-08 | `docs/FDD.md` | Risco | Crescimento da outbox e do histórico | `TRANSCRICAO` | `[09:08] Diego` |
| FDD-RSK-09 | `docs/FDD.md` | Risco | Worker parado sem ninguém perceber | `TRANSCRICAO` | `[09:11] Diego` |
| FDD-RSK-10 | `docs/FDD.md` | Risco | Prazo de três sprints | `TRANSCRICAO` | `[09:46] Larissa` |
| FDD-PEND-01 | `docs/FDD.md` | Questão em Aberto | Tamanho do lote ("batch pequeno") | `TRANSCRICAO` | `[09:08] Diego` |
| FDD-PEND-02 | `docs/FDD.md` | Questão em Aberto | Recuperação de linhas PROCESSING órfãs | `TRANSCRICAO` | `[09:08] Diego` |
| FDD-PEND-03 | `docs/FDD.md` | Questão em Aberto | Codificação do X-Signature | `TRANSCRICAO` | `[09:46] Sofia` |
| FDD-PEND-04 | `docs/FDD.md` | Questão em Aberto | Evento na criação do pedido (create não passa por changeStatus) | `CODIGO` | `src/modules/orders/order.service.ts` |
| FDD-PEND-05 | `docs/FDD.md` | Questão em Aberto | Nova rotação dentro da janela de 24h | `TRANSCRICAO` | `[09:21] Sofia` |
| FDD-PEND-06 | `docs/FDD.md` | Questão em Aberto | Eventos pendentes de endpoint removido ou desativado | `TRANSCRICAO` | `[09:33] Bruno` |
| FDD-PEND-07 | `docs/FDD.md` | Questão em Aberto | Listagem da DLQ para o ADMIN | `TRANSCRICAO` | `[09:35] Diego` |
| FDD-PEND-08 | `docs/FDD.md` | Questão em Aberto | Quanto do corpo da resposta guardar no histórico | `TRANSCRICAO` | `[09:34] Marcos` |
| FDD-PEND-09 | `docs/FDD.md` | Questão em Aberto | Ferramenta de métricas e tracing (projeto não tem nenhuma) | `CODIGO` | `package.json` |
| FDD-DEP-01 | `docs/FDD.md` | Dependência | Sem dependências novas: fetch e crypto nativos do Node >= 20 | `CODIGO` | `package.json` |
| FDD-DEP-02 | `docs/FDD.md` | Dependência | Mesmo MySQL; docker-compose sem mudança | `CODIGO` | `docker-compose.yml` |
| FDD-DEP-03 | `docs/FDD.md` | Dependência | Revisão de segurança antes do deploy | `TRANSCRICAO` | `[09:46] Sofia` |
| FDD-DEP-04 | `docs/FDD.md` | Estratégia de Teste | Testes de integração Vitest + Supertest com banco real | `CODIGO` | `vitest.config.ts` |
| ADR-001 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Outbox no MySQL gravada na mesma transação da mudança de status | `TRANSCRICAO` | `[09:08] Larissa` |
| ADR-001-DEC-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Evento entra na outbox dentro da transação; falha na outbox faz rollback | `TRANSCRICAO` | `[09:40] Bruno` |
| ADR-001-DEC-03 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Função publishWebhookEvent(tx, order, fromStatus, toStatus) recebe o tx da transação | `TRANSCRICAO` | `[09:41] Bruno` |
| ADR-001-DEC-04 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Filtro por status aplicado na inserção da outbox | `TRANSCRICAO` | `[09:34] Bruno` |
| ADR-001-DEC-05 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Payload renderizado (snapshot) na inserção | `TRANSCRICAO` | `[09:52] Larissa` |
| ADR-001-ALT-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa Descartada | Disparo HTTP síncrono no service de orders | `TRANSCRICAO` | `[09:04] Bruno` |
| ADR-001-ALT-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa Descartada | Redis Streams / Redis Cluster (overengineering para time pequeno) | `TRANSCRICAO` | `[09:07] Diego` |
| ADR-001-TO-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Trade-off | Consistência atômica em troca de acoplamento com a transação de changeStatus | `TRANSCRICAO` | `[09:41] Diego` |
| ADR-001-COD-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Integração | Transação $transaction de changeStatus (orders, order_status_history, estoque) | `CODIGO` | `src/modules/orders/order.service.ts` |
| ADR-002 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Worker em polling a cada 2 segundos | `TRANSCRICAO` | `[09:10] Larissa` |
| ADR-002-DEC-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Worker em processo separado da API | `TRANSCRICAO` | `[09:11] Diego` |
| ADR-002-DEC-03 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Entry-point src/worker.ts (novo) e script npm run worker (novo) | `TRANSCRICAO` | `[09:11] Larissa` |
| ADR-002-DEC-04 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | PrismaClient próprio do worker, mesma DATABASE_URL | `TRANSCRICAO` | `[09:30] Bruno` |
| ADR-002-RES-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Restrição | Single-worker; ordem garantida só por order_id | `TRANSCRICAO` | `[09:13] Larissa` |
| ADR-002-ALT-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa Descartada | Trigger de banco para notificar o worker | `TRANSCRICAO` | `[09:09] Diego` |
| ADR-002-ALT-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa Descartada | Worker dentro do processo da API | `TRANSCRICAO` | `[09:11] Diego` |
| ADR-002-RSK-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Risco | Cliente lento bloqueia o worker por até 10s por tentativa (identificado na revisão) | `TRANSCRICAO` | `[09:42] Diego` |
| ADR-002-COD-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Integração | src/server.ts como modelo de bootstrap e graceful shutdown do worker | `CODIGO` | `src/server.ts` |
| ADR-003 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Retry com backoff 1m/5m/30m/2h/12h, 5 tentativas | `TRANSCRICAO` | `[09:17] Larissa` |
| ADR-003-DEC-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | DLQ em tabela separada webhook_dead_letter (payload, motivo, timestamp) | `TRANSCRICAO` | `[09:18] Diego` |
| ADR-003-DEC-03 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Replay manual via POST /admin/webhooks/dead-letter/:id/replay | `TRANSCRICAO` | `[09:18] Diego` |
| ADR-003-DEC-04 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Replay exige role ADMIN reaproveitando requireRole | `TRANSCRICAO` | `[09:36] Larissa` |
| ADR-003-DEC-05 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Restrição | Replay registra em log quem executou (auditoria) | `TRANSCRICAO` | `[09:36] Sofia` |
| ADR-003-INT-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Interpretação: envio inicial + 5 retries = 6 chamadas (~14,6h), a confirmar | `TRANSCRICAO` | `[09:17] Diego` |
| ADR-003-ALT-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa Descartada | 3 tentativas (curto demais para manutenções de 2h) | `TRANSCRICAO` | `[09:16] Diego` |
| ADR-003-ALT-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa Descartada | Retry indefinido (evento pendurado para sempre) | `TRANSCRICAO` | `[09:15] Diego` |
| ADR-003-ALT-03 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa Descartada | Marcar como failed na própria outbox em vez de DLQ | `TRANSCRICAO` | `[09:17] Larissa` |
| ADR-003-RSK-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Risco | Retry pode entregar eventos de um pedido fora de ordem (identificado na revisão) | `TRANSCRICAO` | `[09:12] Diego` |
| ADR-003-COD-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Integração | requireRole existente, hoje usado só em GET /users/:id | `CODIGO` | `src/middlewares/auth.middleware.ts` |
| ADR-004 | `docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md` | Decisão | Garantia de entrega at-least-once | `TRANSCRICAO` | `[09:26] Larissa` |
| ADR-004-DEC-02 | `docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md` | Decisão | X-Event-Id com UUID gerado na entrada da outbox para deduplicação no cliente | `TRANSCRICAO` | `[09:25] Diego` |
| ADR-004-ALT-01 | `docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md` | Alternativa Descartada | Exactly-once (coordenação dos dois lados, muito mais complexo) | `TRANSCRICAO` | `[09:25] Diego` |
| ADR-004-TO-01 | `docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md` | Trade-off | Responsabilidade de deduplicar transferida ao cliente | `TRANSCRICAO` | `[09:25] Sofia` |
| ADR-004-DEP-01 | `docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md` | Dependência | Documentação em destaque no portal de desenvolvedor | `TRANSCRICAO` | `[09:26] Marcos` |
| ADR-005 | `docs/adrs/ADR-005-autenticacao-hmac-sha256-por-endpoint.md` | Decisão | HMAC-SHA256 sobre o corpo, secret por endpoint, rotação com grace period de 24h | `TRANSCRICAO` | `[09:22] Sofia` |
| ADR-005-DEC-02 | `docs/adrs/ADR-005-autenticacao-hmac-sha256-por-endpoint.md` | Decisão | Assinatura enviada no header X-Signature | `TRANSCRICAO` | `[09:20] Sofia` |
| ADR-005-DEC-03 | `docs/adrs/ADR-005-autenticacao-hmac-sha256-por-endpoint.md` | Decisão | Secret antiga válida por 24h após rotação | `TRANSCRICAO` | `[09:21] Sofia` |
| ADR-005-ALT-01 | `docs/adrs/ADR-005-autenticacao-hmac-sha256-por-endpoint.md` | Alternativa Descartada | Secret global da plataforma (se vaza uma, vaza tudo) | `TRANSCRICAO` | `[09:21] Sofia` |
| ADR-005-Q-01 | `docs/adrs/ADR-005-autenticacao-hmac-sha256-por-endpoint.md` | Questão em Aberto | Armazenamento da secret em repouso e algoritmo de geração | `TRANSCRICAO` | `[09:46] Sofia` |
| ADR-005-COD-01 | `docs/adrs/ADR-005-autenticacao-hmac-sha256-por-endpoint.md` | Restrição | redactPaths do logger não cobre secret | `CODIGO` | `src/shared/logger/index.ts` |
| ADR-006 | `docs/adrs/ADR-006-contrato-http-do-webhook.md` | Decisão | Payload JSON enxuto sem itens do pedido | `TRANSCRICAO` | `[09:43] Diego` |
| ADR-006-DEC-02 | `docs/adrs/ADR-006-contrato-http-do-webhook.md` | Decisão | Headers X-Event-Id, X-Signature, X-Timestamp, Content-Type | `TRANSCRICAO` | `[09:44] Diego` |
| ADR-006-DEC-03 | `docs/adrs/ADR-006-contrato-http-do-webhook.md` | Decisão | Header X-Webhook-Id com o id do endpoint | `TRANSCRICAO` | `[09:44] Sofia` |
| ADR-006-DEC-04 | `docs/adrs/ADR-006-contrato-http-do-webhook.md` | Decisão | Timeout de 10s na chamada HTTP; acima disso é falha e retry | `TRANSCRICAO` | `[09:42] Diego` |
| ADR-006-ALT-01 | `docs/adrs/ADR-006-contrato-http-do-webhook.md` | Alternativa Descartada | Guardar só order_id e renderizar no envio | `TRANSCRICAO` | `[09:52] Larissa` |
| ADR-006-TO-01 | `docs/adrs/ADR-006-contrato-http-do-webhook.md` | Trade-off | Contrato público no portal: mudar campos/headers vira breaking change | `TRANSCRICAO` | `[09:40] Marcos` |
| ADR-007 | `docs/adrs/ADR-007-reuso-dos-padroes-do-projeto.md` | Decisão | Reuso máximo dos padrões existentes do projeto | `TRANSCRICAO` | `[09:30] Larissa` |
| ADR-007-DEC-02 | `docs/adrs/ADR-007-reuso-dos-padroes-do-projeto.md` | Decisão | Módulo src/modules/webhooks (novo) com controller, service, repository, routes, schemas | `TRANSCRICAO` | `[09:27] Bruno` |
| ADR-007-DEC-03 | `docs/adrs/ADR-007-reuso-dos-padroes-do-projeto.md` | Decisão | Códigos de erro com prefixo WEBHOOK_ | `TRANSCRICAO` | `[09:29] Larissa` |
| ADR-007-DEC-04 | `docs/adrs/ADR-007-reuso-dos-padroes-do-projeto.md` | Decisão | Error middleware e Pino reaproveitados sem mudança | `TRANSCRICAO` | `[09:29] Bruno` |
| ADR-007-COD-01 | `docs/adrs/ADR-007-reuso-dos-padroes-do-projeto.md` | Integração | Classe AppError base dos erros do módulo | `CODIGO` | `src/shared/errors/app-error.ts` |
| ADR-007-COD-02 | `docs/adrs/ADR-007-reuso-dos-padroes-do-projeto.md` | Integração | Classes InsufficientStockError / InvalidStatusTransitionError como modelo | `CODIGO` | `src/shared/errors/http-errors.ts` |
| ADR-007-COD-03 | `docs/adrs/ADR-007-reuso-dos-padroes-do-projeto.md` | Integração | Error middleware centralizado trata AppError, Zod e Prisma | `CODIGO` | `src/middlewares/error.middleware.ts` |
| ADR-007-COD-04 | `docs/adrs/ADR-007-reuso-dos-padroes-do-projeto.md` | Integração | Composition root buildControllers | `CODIGO` | `src/app.ts` |
