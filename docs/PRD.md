# PRD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Autor** | Ricardo Gehrke Filho |
| **Responsável de produto** | Marcos (Product Manager) |
| **Status** | Aprovado em reunião técnica; detalhes técnicos em revisão no [RFC](RFC.md) |
| **Data** | 2026-12-07 |
| **Documentos relacionados** | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md) |

> Citações `[hh:mm] Nome` remetem à [transcrição da reunião](../TRANSCRICAO.md). Este documento responde *por que* e *o quê*; o *como* está no [RFC](RFC.md) (arquitetura) e no [FDD](FDD.md) (implementação).

## 1. Resumo e contexto

O OMS passa a **avisar automaticamente os clientes B2B quando o status de um pedido muda**, enviando uma notificação HTTP (webhook) para um endereço cadastrado por eles. Hoje o OMS não tem nenhum mecanismo de notificação externa, e os clientes só descobrem mudanças consultando a API repetidamente.

A feature nasce de um pedido formal de três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) `[09:00] Marcos`. Foi desenhada numa reunião entre Tech Lead, PM, engenharia de Pedidos, engenharia de Plataforma e Segurança, que fechou as decisões principais e deixou algumas questões para revisão `[09:48] Larissa`.

## 2. Problema e motivação

- **Integração lenta e cara para o cliente.** Os clientes fazem polling em `GET /orders` "de tempos em tempos" para ver se algo mudou `[09:00] Marcos`.
- **Risco comercial.** A Atlas sinalizou que pode migrar para um concorrente se a entrega não sair até o fim do trimestre `[09:00] Marcos`, e depois pediu a feature para o fim de novembro `[09:45] Marcos`.
- **Expectativa de "tempo real".** Para os clientes, qualquer coisa abaixo de 10 segundos já é tempo real; o importante é não precisarem ficar atualizando manualmente `[09:02] Marcos`.

## 3. Público-alvo e cenários de uso

### 3.1 Público

| Público | Necessidade | Origem |
| --- | --- | --- |
| **Clientes B2B integrados** (sistemas da Atlas, MaxDistribuição, Nova Cargo) | Receber mudanças de status sem polling | `[09:00] Marcos` |
| **Usuários que representam o cliente na plataforma** | Cadastrar e gerenciar os webhooks pela API, autenticados com o JWT do OMS | `[09:32] Marcos` |
| **Administradores (ADMIN)** | Reprocessar notificações que falharam definitivamente | `[09:36] Sofia` |
| **Produto (Marcos)** | Documentar a integração no portal de desenvolvedor | `[09:26] Marcos`, `[09:40] Marcos` |

### 3.2 Cenários de uso

| # | Cenário | Origem |
| --- | --- | --- |
| C-01 | A Atlas cadastra um webhook dizendo que só quer saber quando o pedido vira `SHIPPED` e `DELIVERED`. Quando um pedido dela é despachado, o sistema dela recebe a notificação em segundos e para de fazer polling | `[09:33] Marcos`, `[09:02] Marcos` |
| C-02 | O endpoint de um cliente fica fora do ar por 2 horas em manutenção planejada. As notificações do período são retentadas e chegam quando ele volta | `[09:16] Diego` |
| C-03 | O cliente recebe a mesma notificação duas vezes e descarta a repetida pelo identificador do evento | `[09:25] Diego` |
| C-04 | Um cliente vaza a secret em log. Ele pede uma nova e tem 24h para atualizar os sistemas antes de a antiga parar de valer | `[09:21] Sofia`, `[09:22] Diego` |
| C-05 | Um cliente fica fora do ar por mais de 15 horas. As notificações que esgotaram as tentativas ficam guardadas e um ADMIN as reprocessa depois | `[09:17] Marcos`, `[09:18] Diego` |
| C-06 | O cliente investiga um problema consultando o histórico das últimas entregas: o que foi enviado, se deu certo, o que o endpoint dele respondeu e quanto tempo levou | `[09:34] Marcos` |
| C-07 | Um cliente com vários endpoints cadastrados identifica qual cadastro gerou cada notificação | `[09:44] Sofia` |

## 4. Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta | Origem |
| --- | --- | --- | --- | --- |
| OBJ-01 | Notificar em "tempo real" | Tempo entre a mudança de status e a entrega da notificação, com o endpoint do cliente respondendo normalmente | **< 10 segundos** | `[09:02] Marcos`; o desenho tem pior caso de 2s de espera do worker `[09:10] Larissa` |
| OBJ-02 | Atender os clientes que pediram a feature | Clientes solicitantes integrados recebendo notificações | **3 de 3** (Atlas, MaxDistribuição, Nova Cargo) | `[09:00] Marcos` |
| OBJ-03 | Nunca perder uma mudança de status | Mudanças de status confirmadas sem evento registrado para os webhooks interessados | **0** | `[09:40] Bruno` |
| OBJ-04 | Tolerar indisponibilidade do cliente | Janela de retentativa antes de considerar falha definitiva | **~15 horas** (5 retentativas: 1m, 5m, 30m, 2h, 12h) | `[09:17] Diego`, `[09:17] Larissa` |
| OBJ-05 | Entregar no prazo do cliente | Prazo de desenvolvimento, com revisão de segurança incluída | **3 sprints** | `[09:46] Larissa`, `[09:47] Larissa` |

**Indicadores de acompanhamento (sem meta definida na reunião).** Volume de notificações por cliente, taxa de envio para a DLQ e falhas repetidas por endpoint. Eles são o insumo das decisões adiadas sobre rate limiting de saída `[09:39] Larissa` e aviso por email "depois que a gente medir o impacto" `[09:37] Larissa`. A redução do polling em `GET /orders` é o efeito esperado `[09:00] Marcos`, mas não teve meta numérica definida.

## 5. Escopo

### 5.1 Incluso

- Notificação de saída a cada mudança de status de pedido, para os webhooks do customer que pediram aquele status `[09:02] Marcos`, `[09:33] Marcos`.
- Gestão de webhooks pela API: cadastrar, listar, editar, remover e rotacionar secret `[09:31] Marcos`, `[09:33] Bruno`, `[09:21] Sofia`.
- Histórico de entregas por webhook `[09:34] Marcos`.
- Retentativas automáticas e fila de falhas definitivas (DLQ) com reprocessamento manual por ADMIN `[09:17] Larissa`, `[09:18] Diego`, `[09:36] Larissa`.
- Assinatura das notificações e identificação do evento para deduplicação `[09:22] Sofia`, `[09:26] Larissa`.
- Documentação da integração no portal de desenvolvedor `[09:40] Marcos`.

### 5.2 Fora de escopo

| Item | Situação | Origem |
| --- | --- | --- |
| **Aviso por email** ao cliente quando o webhook falha repetidamente | Descartado nesta fase; talvez na próxima, depois de medir o impacto | `[09:37] Larissa`, `[09:38] Marcos` |
| **Painel visual** para o cliente ver seus webhooks | Descartado; é projeto separado do time de frontend. Nesta fase, só endpoints | `[09:40] Larissa` |
| **Rate limiting de saída** por cliente | Adiado; "observar e decidir depois" | `[09:39] Diego`, `[09:39] Larissa` |
| **Webhooks de entrada** (cliente enviando para a plataforma) | Fora: os clientes querem receber, não mandar | `[09:02] Marcos` |
| **Garantia de ordem global** entre pedidos | Fora; os clientes não pediram. A ordem vale por pedido | `[09:13] Larissa`, `[09:14] Marcos` |
| **Garantia exactly-once** (nunca duplicar) | Descartada; a entrega é at-least-once | `[09:25] Diego` |
| **Múltiplos workers** em paralelo | Adiado; "problema do futuro" | `[09:13] Diego` |
| **Arquivamento** de notificações entregues | Fora desta feature | `[09:08] Diego` |
| **Itens do pedido** na notificação | Fora; o cliente consulta o pedido se precisar | `[09:43] Diego` |

## 6. Requisitos funcionais

| ID | Requisito | Origem |
| --- | --- | --- |
| RF-01 | Quando o status de um pedido muda, o sistema notifica os webhooks ativos do customer do pedido que pediram aquele status | `[09:00] Marcos`, `[09:34] Bruno` |
| RF-02 | O usuário cadastra um webhook informando o customer, a URL e a lista de status de interesse; o customer vem no body ou no path, não do token | `[09:31] Marcos`, `[09:32] Larissa` |
| RF-03 | No cadastro, a plataforma gera a secret do webhook e a devolve ao usuário | `[09:31] Marcos` |
| RF-04 | O usuário lista os webhooks de um customer | `[09:33] Bruno` |
| RF-05 | O usuário edita um webhook (URL, status de interesse, ativo ou inativo) | `[09:33] Bruno`, `[09:21] Bruno` |
| RF-06 | O usuário remove um webhook | `[09:33] Bruno` |
| RF-07 | Cada webhook recebe só os status que escolheu; se nenhum webhook do customer quer aquele status, nada é gerado | `[09:33] Marcos`, `[09:34] Bruno` |
| RF-08 | O usuário pede uma nova secret; a anterior continua válida por 24h e depois deixa de valer | `[09:21] Sofia` |
| RF-09 | O usuário consulta o histórico das últimas entregas de um webhook: sucesso ou falha, payload, resposta e tempo de resposta | `[09:34] Marcos` |
| RF-10 | Se o endpoint do cliente falha ou não responde, o sistema retenta automaticamente em 1m, 5m, 30m, 2h e 12h | `[09:17] Larissa` |
| RF-11 | Esgotadas as retentativas, a notificação vai para uma fila de falhas definitivas, com o payload, o motivo e o momento da falha | `[09:18] Diego` |
| RF-12 | Um ADMIN reprocessa manualmente uma notificação da fila de falhas, e o sistema registra quem fez | `[09:18] Diego`, `[09:36] Sofia`, `[09:36] Larissa` |
| RF-13 | Cada notificação é assinada para o cliente verificar que veio da plataforma e não foi alterada | `[09:19] Sofia`, `[09:20] Sofia` |
| RF-14 | Cada notificação leva um identificador único do evento (para deduplicação), o identificador do webhook e o momento do envio | `[09:25] Diego`, `[09:44] Diego`, `[09:44] Sofia` |
| RF-15 | A notificação traz o identificador e o número do pedido, os status de origem e destino, o customer, o momento da mudança e campos básicos como o total; sem itens | `[09:43] Diego` |
| RF-16 | A notificação reflete o pedido no momento da mudança, mesmo que ele seja alterado depois | `[09:52] Larissa` |

## 7. Requisitos não funcionais

| ID | Requisito | Origem |
| --- | --- | --- |
| RNF-01 | **Latência:** notificação entregue em menos de 10s em condições normais; até 2s de espera pelo worker são aceitos | `[09:02] Marcos`, `[09:10] Larissa` |
| RNF-02 | **Consistência:** não pode existir mudança de status sem notificação registrada, nem notificação de mudança desfeita | `[09:06] Diego`, `[09:40] Bruno` |
| RNF-03 | **Isolamento:** clientes lentos ou fora do ar não podem travar nem desfazer mudanças de status | `[09:04] Bruno` |
| RNF-04 | **Disponibilidade:** o envio continua funcionando quando a API reinicia | `[09:11] Diego` |
| RNF-05 | **Entrega at-least-once:** o cliente pode receber a mesma notificação mais de uma vez e deve deduplicar | `[09:24] Diego`, `[09:26] Larissa` |
| RNF-06 | **Ordem:** garantida só por pedido e com um único worker; sem ordem global | `[09:13] Larissa` |
| RNF-07 | **Transporte seguro:** a URL do webhook precisa ser `https`; `http` é recusado com erro de validação | `[09:23] Sofia` |
| RNF-08 | **Secret por endpoint:** cada webhook tem a sua, nunca uma global | `[09:21] Sofia` |
| RNF-09 | **Tamanho:** notificação limitada a 64KB; acima disso é erro, sem truncar | `[09:23] Sofia`, `[09:24] Larissa` |
| RNF-10 | **Timeout:** o endpoint do cliente tem até 10s para responder; depois disso conta como falha | `[09:42] Diego` |
| RNF-11 | **Autorização:** gestão de webhooks para qualquer usuário autenticado (por enquanto); reprocessamento só para ADMIN | `[09:37] Sofia`, `[09:36] Sofia` |
| RNF-12 | **Auditoria:** todo reprocessamento registra quem o executou | `[09:36] Sofia` |
| RNF-13 | **Sem infraestrutura nova:** usar o MySQL e a stack existentes | `[09:07] Diego`, `[09:11] Diego` |
| RNF-14 | **Padrões do projeto:** novo módulo no mesmo formato dos demais, erros com prefixo `WEBHOOK_`, mesmo logger e tratamento de erros | `[09:30] Larissa`, `[09:29] Larissa` |

## 8. Decisões e trade-offs principais

| Decisão | Trade-off aceito | ADR |
| --- | --- | --- |
| Registrar o evento numa outbox no MySQL, junto com a mudança de status | Consistência total sem infraestrutura nova, em troca de mais trabalho na transação de status | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Worker separado consultando a cada 2s | Até 2s de atraso e um único worker, em troca de simplicidade e ordem por pedido | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| 5 retentativas em ~15h, depois fila de falhas com reprocessamento manual | Notificações podem atrasar horas; reprocessamento depende de um ADMIN | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| At-least-once com identificador de evento | O cliente precisa deduplicar; em troca, a plataforma fica muito mais simples que exactly-once | [ADR-004](adrs/ADR-004-entrega-at-least-once-com-x-event-id.md) |
| Assinatura HMAC-SHA256 com secret por endpoint e rotação de 24h | O cliente precisa implementar a verificação; vazamento de uma secret afeta só um endpoint | [ADR-005](adrs/ADR-005-autenticacao-hmac-sha256-por-endpoint.md) |
| Payload enxuto e timeout de 10s | O cliente faz uma chamada extra se quiser os itens; endpoints lentos contam como falha | [ADR-006](adrs/ADR-006-contrato-http-do-webhook.md) |
| Reuso dos padrões do projeto | Menos liberdade no módulo novo, em troca de consistência e menos código novo | [ADR-007](adrs/ADR-007-reuso-dos-padroes-do-projeto.md) |

Pontos ainda não decididos, como o paralelismo do envio, a ordem durante as retentativas e o armazenamento da secret, estão nas [questões em aberto do RFC](RFC.md#5-questões-em-aberto).

## 9. Dependências

| Dependência | Responsável | Origem |
| --- | --- | --- |
| Revisão de segurança do código (HMAC e geração de secret), com pelo menos dois dias úteis antes do deploy | Sofia | `[09:46] Sofia`, `[09:49] Sofia` |
| Documentação da integração no portal de desenvolvedor, com destaque para a deduplicação | Marcos | `[09:26] Marcos`, `[09:40] Marcos` |
| Confirmação do prazo e comunicação com os clientes | Marcos | `[09:47] Marcos`, `[09:49] Marcos` |
| Sessão de revisão do design antes de começar a codar | Larissa, Bruno, Diego | `[09:50] Larissa` |
| Usuários na plataforma que representam cada cliente, para gerenciar os webhooks | Operação / clientes | `[09:32] Marcos` |
| Mudança de status de pedidos existente (`changeStatus` em `src/modules/orders/order.service.ts`) | Time de Pedidos | `[09:40] Bruno` |

## 10. Riscos e mitigação

| ID | Risco | Probabilidade | Impacto | Mitigação | Origem |
| --- | --- | --- | --- | --- | --- |
| RSK-01 | **Prazo:** não entregar até o fim de novembro e perder a Atlas | Média: estimativa de 3 sprints feita "no chute" | Alto: cliente ameaçou migrar | Escopo enxuto (sem email, painel ou rate limiting); revisão de segurança já dentro das 3 sprints; Marcos confirma o prazo com a Atlas | `[09:00] Marcos`, `[09:45] Marcos`, `[09:46] Larissa`, `[09:47] Marcos` |
| RSK-02 | **Cliente lento atrasa as notificações de todos**, estourando os 10s | Média: basta um endpoint lento com vários eventos | Alto: compromete o objetivo principal (OBJ-01) | Decidir a estratégia de envio na revisão do RFC (Q-06); acompanhar a duração do processamento | RFC Q-06, `[09:42] Diego` |
| RSK-03 | **Cliente não deduplica** e processa a mesma notificação duas vezes | Média: a responsabilidade fica com o cliente | Médio: efeito duplicado no sistema do cliente | Identificador de evento em toda notificação; destaque no portal | `[09:25] Sofia`, `[09:26] Marcos` |
| RSK-04 | **Vazamento de secret** permite forjar notificações | Média: já aconteceu com um cliente | Alto: notificações falsas aceitas pelo cliente | Secret por endpoint; rotação com 24h de convivência; secret nunca em logs | `[09:21] Sofia`, `[09:22] Diego` |
| RSK-05 | **Volume alto** para um cliente (ex.: 50 pedidos mudando em um minuto) sobrecarrega o endpoint dele | Média: cenário levantado na reunião | Médio: falhas e retentativas no cliente | Rate limiting adiado; observar o volume por cliente e decidir depois | `[09:38] Diego`, `[09:39] Larissa` |
| RSK-06 | **Notificações fora de ordem** quando uma delas entra em retentativa | Média: ocorre a cada falha temporária | Médio: o cliente pode ver `SHIPPED` antes de `PAID` | Decidir na revisão do RFC (Q-07); a notificação traz status de origem, destino e horário | RFC Q-07, `[09:43] Diego` |
| RSK-07 | **Cliente fora do ar por mais de ~15h** tem notificações enviadas para a fila de falhas | Baixa: Marcos considera um problema sério do próprio cliente | Médio: cliente sem notificações até o reprocessamento | Fila de falhas preservada; reprocessamento por ADMIN; o pedido continua consultável na API | `[09:17] Marcos`, `[09:18] Diego`, `[09:43] Diego` |

## 11. Critérios de aceitação

| ID | Critério | Requisitos |
| --- | --- | --- |
| AC-01 | Dado um webhook ativo que pediu `SHIPPED`, quando um pedido do customer muda para `SHIPPED`, então o endpoint recebe a notificação em menos de 10s | RF-01, RF-07, RNF-01 |
| AC-02 | Dado um webhook que não pediu `PAID`, quando um pedido muda para `PAID`, então nenhuma notificação é gerada para ele | RF-07 |
| AC-03 | Ao cadastrar um webhook com URL `https`, o usuário recebe a secret; com URL `http`, recebe erro de validação | RF-02, RF-03, RNF-07 |
| AC-04 | O usuário consegue listar, editar e remover os webhooks de um customer | RF-04, RF-05, RF-06 |
| AC-05 | Após rotacionar a secret, notificações verificadas com a secret anterior continuam aceitas por 24h e deixam de ser aceitas depois | RF-08 |
| AC-06 | Com o endpoint do cliente fora do ar, a notificação é retentada em 1m, 5m, 30m, 2h e 12h, e então vai para a fila de falhas com o motivo | RF-10, RF-11 |
| AC-07 | Um ADMIN reprocessa uma notificação da fila de falhas e o registro mostra quem fez; um usuário não ADMIN recebe acesso negado | RF-12, RNF-11, RNF-12 |
| AC-08 | O cliente valida a assinatura de cada notificação com a sua secret e identifica o evento e o webhook pelos headers | RF-13, RF-14 |
| AC-09 | O histórico de entregas mostra, para cada tentativa, sucesso ou falha, payload, resposta e tempo | RF-09 |
| AC-10 | Se a gravação da notificação falhar, a mudança de status do pedido também é desfeita | RNF-02 |
| AC-11 | Reiniciar a API não interrompe o envio das notificações pendentes | RNF-04 |
| AC-12 | A revisão de segurança de Sofia foi concluída e o guia de integração está publicado no portal antes da liberação aos clientes | Dependências |

Os critérios técnicos detalhados estão no [FDD, seção 11](FDD.md#11-critérios-de-aceite-técnicos).

## 12. Estratégia de testes e validação

| Nível | O que valida | Como |
| --- | --- | --- |
| **Testes de integração da API** | Cadastro, listagem, edição, remoção, rotação, histórico e reprocessamento, incluindo erros e permissões (AC-03, AC-04, AC-07, AC-09) | Padrão existente do projeto: Vitest + Supertest com banco real (`tests/`, `vitest.config.ts`) |
| **Testes da mudança de status** | Notificação registrada junto com a mudança, filtro por status e rollback em caso de falha (AC-01, AC-02, AC-10) | Novos casos ao lado dos testes de pedidos (`tests/orders.test.ts`) |
| **Testes do worker** | Envio, assinatura, headers, timeout, sequência de retentativas e fila de falhas (AC-05, AC-06, AC-08) | Processador chamado contra um endpoint HTTP local de teste, com controle do relógio para simular o backoff |
| **Revisão de segurança** | HMAC, geração e rotação de secret, ausência de secret em logs | Revisão de código por Sofia, pelo menos dois dias úteis antes do deploy `[09:46] Sofia` |
| **Revisão de design** | Resolução das questões em aberto do RFC antes da implementação | Sessão com Larissa, Bruno e Diego `[09:50] Larissa` |
| **Validação em produção** | Metas OBJ-01 (latência < 10s) e OBJ-03 (zero mudança sem evento) e indicadores de acompanhamento | Logs e métricas definidos no [FDD, seção 9](FDD.md#9-observabilidade) |
| **Validação com clientes** | OBJ-02: os três clientes integrados | Acompanhamento por Marcos, que mantém o contato com os clientes `[09:49] Marcos` |
