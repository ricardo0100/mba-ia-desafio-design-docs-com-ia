# ADR-006: Contrato HTTP do webhook (payload enxuto, headers e timeout de 10s)

**Data da decisão:** reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data de calendário)  
**Decisores:** Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. Segurança)  
**ADRs relacionados:**

- Depende de: [ADR-001](ADR-001-outbox-no-mysql.md) — Outbox transacional no MySQL dentro da transação de mudança de status
- Depende de: [ADR-002](ADR-002-worker-separado-em-polling.md) — Worker em processo separado com polling de 2s e ordenação por order_id (single-worker)
- Relacionado a: [ADR-004](ADR-004-entrega-at-least-once-com-x-event-id.md) — Entrega at-least-once com idempotência no cliente via X-Event-Id
- Relacionado a: [ADR-005](ADR-005-autenticacao-hmac-sha256-por-endpoint.md) — Assinatura HMAC-SHA256 com secret única por endpoint e rotação com grace period de 24h

> **Nota:** o módulo WEBHOOKS é **planejado** e ainda não existe no código. Afirmações sobre a reunião citam `[hh:mm] Nome` de [`TRANSCRICAO.md`](../../TRANSCRICAO.md); caminhos de arquivo citados existem no repositório, salvo quando marcados como "(planejado)".

## Status

Aceito. Decidido na reunião técnica e confirmado no resumo final, sem objeções [09:48] Larissa, [09:49] Diego, [09:49] Bruno.

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram para ser notificados quando o status de seus pedidos muda, em vez de consultar `GET /orders` periodicamente [09:00] Marcos. Para eles, "tempo real" é qualquer coisa abaixo de 10 segundos [09:02] Marcos. Os webhooks são somente de saída: a plataforma envia, os clientes recebem [09:02] Marcos.

Como o endpoint do cliente fica fora da infraestrutura da plataforma, o formato da requisição passa a ser um contrato externo com todos os clientes. Era preciso fixar três pontos: o conteúdo do corpo, os headers e o tempo máximo de espera pela resposta. O Product Manager documentará a integração no portal de desenvolvedores [09:40] Marcos.

O módulo WEBHOOKS é planejado e ainda não existe no código. Este ADR registra a decisão da reunião, não uma implementação existente. Detalhes de exemplos de payload ficam para o design doc (FDD).

Pontos relacionados que a reunião tratou como requisitos, não como decisões arquiteturais: URL obrigatoriamente `https` [09:23] Sofia e limite de 64 KB por payload, com erro (sem truncar) ao ultrapassar [09:23] Sofia, [09:24] Diego, [09:24] Larissa.

## Decisão

Escolhida a opção "payload enxuto com headers de identificação e timeout de 10s", pelos motivos abaixo.

**Payload.** Corpo JSON com um conjunto básico de campos: identificador do evento, tipo do evento (por exemplo `order.status_changed`), timestamp ISO 8601, identificação do pedido (id e número), status anterior e novo, `customer_id` e campos básicos do pedido, como o total em centavos. Itens do pedido não são enviados "pra não inflar"; quem precisar de detalhes consulta `GET /orders/:id` depois [09:43] Diego, [09:44] Bruno. Os nomes exatos e exemplos completos ficam no FDD.

**Headers.** A requisição leva `X-Event-Id` (UUID do evento), `X-Signature` (HMAC), `X-Timestamp` (momento do envio, para o cliente detectar replay attack se quiser) e `Content-Type: application/json` [09:44] Diego. Por sugestão de Sofia, também leva `X-Webhook-Id`, o id do cadastro do webhook, para clientes com vários endpoints saberem qual cadastro originou o envio [09:44] Sofia, [09:45] Diego.

**Timeout.** A chamada HTTP do worker espera no máximo 10 segundos. Sem resposta nesse prazo, a tentativa conta como falha e o evento é marcado para retry [09:42] Diego, [09:42] Sofia.

**Snapshot.** O corpo é gravado já renderizado no momento da inserção na outbox, de modo que o evento reflita o estado do pedido quando o status mudou [09:52] Larissa, [09:52] Diego, [09:52] Bruno.

## Alternativas Consideradas

1. **Payload enxuto, sem itens, gravado como snapshot (escolhida).** Ver seção Decisão.
2. **Incluir os itens do pedido no payload.** Rejeitada: o payload ficaria inflado [09:43] Diego.
3. **Guardar só o `order_id` na outbox e renderizar o payload no momento do envio.** Rejeitada: se o pedido mudasse depois, o evento deixaria de refletir o estado da mudança, gerando "caso esquisito" [09:51] Bruno, [09:52] Larissa, [09:52] Diego.

Não houve discussão de outros valores de timeout nem de alternativas para os nomes dos headers; o único ajuste foi o acréscimo de `X-Webhook-Id` [09:44] Sofia.

## Consequências

### Positivas

- Payload pequeno, que reduz tamanho e a exposição de dados de pedidos para fora da infraestrutura (inferência a partir de [09:19] Sofia e [09:43] Diego, não afirmada literalmente na reunião).
- O cliente consegue deduplicar por `X-Event-Id` [09:25] Diego, distinguir entre seus cadastros por `X-Webhook-Id` [09:44] Sofia e detectar replay por `X-Timestamp` [09:44] Diego.
- Um cliente lento não prende o worker indefinidamente: após 10 s a tentativa falha e segue o fluxo de retry [09:42] Diego. Ainda assim, cada tentativa contra um cliente lento pode ocupar o worker por até 10 s e atrasar os eventos de outros clientes; esse efeito está registrado nas consequências negativas do [ADR-002](ADR-002-worker-separado-em-polling.md).
- O evento reflete o estado do pedido no momento da mudança, mesmo que o pedido seja alterado depois [09:52] Larissa.

### Negativas

- O cliente que precisar de detalhes, como os itens, precisa fazer uma segunda chamada a `GET /orders/:id` [09:43] Diego.
- O contrato será publicado aos clientes no portal de desenvolvedor para que integrem via API [09:40] Marcos, e a semântica at-least-once será documentada ali em destaque [09:26] Marcos. A partir daí os clientes dependem dos nomes de campos e headers, e alterá-los passa a ser breaking change.
- A estratégia de versionamento do `event_type` e do payload não foi discutida e permanece em aberto.
- Clientes cuja resposta demore mais de 10 s terão a entrega tratada como falha, mesmo que processem o evento, o que reforça a necessidade de deduplicação por `X-Event-Id` [09:42] Diego, [09:25] Diego.

**Trade-off explícito:** optou-se por um payload enxuto e um timeout curto, em troca de impor ao cliente uma segunda chamada para obter detalhes e a necessidade de responder rápido e de deduplicar eventos.

## Referências

- Transcrição da reunião: `docs/context/TRANSCRICAO.md` ([09:42] a [09:45] Diego, Sofia, Bruno; [09:51] a [09:52] Bruno, Larissa)
- `src/modules/orders/order.routes.ts:17` (rota `GET /orders/:id`, usada pelo cliente para detalhes)
- `src/modules/orders/order.service.ts:126` (mudança de status, origem dos dados do snapshot)
- Planejado, ainda inexistente: `src/modules/webhooks/` [09:27] Bruno, [09:30] Larissa
