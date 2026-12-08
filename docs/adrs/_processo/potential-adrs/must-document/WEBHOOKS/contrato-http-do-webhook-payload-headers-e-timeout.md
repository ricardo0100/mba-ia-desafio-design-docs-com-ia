# ADR Potencial: Contrato HTTP do webhook (payload enxuto, headers e timeout de 10s)

**Módulo**: WEBHOOKS
**Categoria**: Arquitetura / Contrato de integração
**Prioridade**: Must Document (Score: 105)
**Data de Identificação**: 2026-12-07

> Módulo PLANEJADO: evidência da transcrição e de arquivos reais. Consolidado em um único ADR para respeitar o Red Flag 5 (cada item isolado seria granular demais). Sem histórico git relevante.

---

## O que foi identificado

Payload JSON com `event_id`, `event_type` (`order.status_changed`), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos como `total_cents`; sem itens, pois o cliente consulta `GET /orders/:id` se quiser detalhes [09:43] Diego, [09:44] Bruno. Headers: `X-Event-Id`, `X-Signature`, `X-Timestamp` (envio; permite ao cliente detectar replay attack), `Content-Type: application/json` [09:44] Diego, e `X-Webhook-Id` (id do cadastro do webhook), sugerido por Sofia [09:44] Sofia e aceito [09:45] Diego. Timeout da chamada HTTP: 10 s; excedido, conta como falha e vai para retry [09:42] Diego. O corpo é um snapshot gravado na inserção da outbox [09:52] Larissa.

## Por que isso merece um ADR

- **Impacto**: contrato externo versionável com todos os clientes; mudanças futuras são breaking changes.
- **Trade-offs**: payload enxuto reduz tamanho e exposição de dados, mas obriga o cliente a uma segunda chamada por detalhes.
- **Complexidade**: baixa; valor está em fixar o contrato.
- **Conhecimento da equipe**: PM documentará no portal [09:40] Marcos.
- **Implicações futuras**: clientes dependem dos nomes dos campos e headers.

## Evidência encontrada

### Arquivos-chave (reais)
- [`src/modules/orders/order.routes.ts`](../../../../../../src/modules/orders/order.routes.ts) - `GET /orders/:id`, usado pelo cliente para buscar detalhes.
- [`src/modules/orders/order.service.ts`](../../../../../../src/modules/orders/order.service.ts) - origem dos dados do snapshot (`order`, `fromStatus`, `toStatus`).

### Alternativas discutidas na reunião
- **Incluir itens no payload**: rejeitado "pra não inflar" [09:43] Diego.
- Limite de 64 KB com erro (sem truncar) [09:23] Sofia, [09:24] Larissa, e `https` obrigatório [09:23] Sofia foram classificados como requisitos/validações, não decisões arquiteturais; mencionados aqui só como restrições.

### Análise de impacto
- Introdução: não implementada. Afeta WEBHOOKS e clientes.

## Questões a responder no ADR
- Estratégia de versionamento do `event_type`/payload (não discutida).

## ADRs potenciais relacionados
- `assinatura-hmac-sha256-secret-por-endpoint-com-rotacao.md`
- `entrega-at-least-once-com-x-event-id.md`
- `outbox-transacional-mysql-na-transacao-de-status.md`
