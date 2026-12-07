# ADR-005: Garantia de entrega at-least-once com deduplicação via `X-Event-Id`

- **Status:** Aceito
- **Data:** reunião técnica de quinta-feira, 09:00 (decidido às [09:26])
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma)
- **Consultados:** Sofia (Segurança), Marcos (PM), Bruno (Pedidos)

## Contexto

Com outbox, worker e retry ([ADR-001](ADR-001-outbox-no-mysql.md), [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md)), alguns cenários fazem o mesmo evento ser enviado mais de uma vez:

- o cliente processa o evento, mas responde depois do timeout de 10s;
- o worker cai depois do envio e antes de marcar como entregue;
- um administrador faz replay a partir da DLQ.

Garantir entrega única exigiria coordenar os dois lados ([09:25] Diego).

## Decisão

1. **A garantia é at-least-once:** o cliente pode receber o mesmo evento mais de uma vez e precisa estar preparado ([09:24] Diego).
2. **Cada evento tem um UUID gerado quando entra na outbox**, enviado no header `X-Event-Id` e no campo `event_id` do payload. O cliente faz a deduplicação por esse identificador ([09:25] Diego).
3. O identificador é **único por evento**. Retentativas e replays mandam o mesmo `X-Event-Id` ([09:25] Diego). Quando o mesmo evento vai para vários endpoints do cliente, o header `X-Webhook-Id` diz qual cadastro recebeu ([09:44] Sofia, [09:45] Diego). Ver [ADR-007](ADR-007-payload-snapshot-e-filtro-na-insercao.md).
4. O header `X-Timestamp` acompanha cada envio, para o cliente poder detectar replay attacks se quiser ([09:44] Diego).
5. O PM documenta com destaque, no portal do desenvolvedor, a obrigação de fazer deduplicação ([09:26] Marcos).

## Alternativas consideradas

### A1. Exactly-once, descartada

- **Prós:** o cliente não precisa deduplicar.
- **Contras:** exige coordenação dos dois lados (confirmação e estado compartilhado) e é muito mais complexo ([09:25] Diego).

### A2. At-most-once (sem retry), descartada implicitamente

- **Prós:** nunca há duplicata.
- **Contras:** perde eventos sempre que o cliente estiver indisponível, o que contradiz a política de retry do [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md) e o objetivo de não deixar o cliente sem saber das mudanças ([09:02] Marcos).

## Consequências

### Positivas

- Nenhum evento confirmado na outbox se perde sem registro: ele é entregue ou vai para a DLQ.
- Retry e replay são seguros para o cliente que deduplica.
- Segue o padrão de mercado (Stripe, GitHub), o que facilita a integração ([09:25] Diego).

### Negativas

- A responsabilidade de deduplicar passa para o cliente ([09:25] Sofia).
- Um cliente que não deduplica pode processar a mesma mudança de status duas vezes.
- Não há garantia de ordem global. A ordem só vale por pedido e com worker único (limitação do [ADR-002](ADR-002-worker-separado-em-polling.md)).

### Trade-off

Aceita-se duplicação possível, com um mecanismo simples para resolvê-la, em troca de robustez e simplicidade. Diego estimou que at-least-once com `event_id` resolve 99% dos casos ([09:25]).

## Referências

- Transcrição: [09:24]–[09:26], [09:44]–[09:45]
- Relacionados: [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md), [ADR-004](ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md), [ADR-007](ADR-007-payload-snapshot-e-filtro-na-insercao.md)
