# ADR-XXX: Entrega at-least-once com idempotência no cliente via X-Event-Id

**Status:** Aceito
**Data:** [PRECISA DE INPUT: data da reunião não consta em docs/context/TRANSCRICAO.md (apenas "quinta-feira"); informar DD-MM-AAAA]
**ADRs Relacionados:** ADR sobre política de retry, backoff e dead letter com replay admin; ADR sobre contrato HTTP do webhook (payload, headers e timeout) (ambos ainda sem número)

> Nota: WEBHOOKS é um módulo PLANEJADO, ainda sem código. As afirmações abaixo vêm da reunião técnica (docs/context/TRANSCRICAO.md), citadas como `[hh:mm] Nome`.

## Contexto

A plataforma enviará webhooks de saída para clientes B2B quando o status de um pedido mudar [09:00] Marcos. O envio será feito por um worker separado a partir de uma outbox, com retry e backoff exponencial até um teto de tentativas, seguido de DLQ [09:15] Diego. Nesse desenho, um envio pode chegar ao cliente e o reenvio ainda acontecer, de modo que o mesmo evento pode ser recebido mais de uma vez [09:24] Diego.

Era preciso definir qual garantia de entrega a plataforma oferece e como o cliente distingue um evento repetido de um novo. Diego propôs enviar um identificador único por evento no header X-Event-Id, um UUID gerado quando o evento entra na outbox, para o cliente deduplicar do lado dele [09:25] Diego. Sofia observou que isso transfere responsabilidade ao cliente [09:25] Sofia.

O padrão de UUID segue o restante do projeto, onde as chaves primárias são UUID [09:51] Larissa.

## Direcionadores da Decisão

- Garantir que um evento não se perca quando o cliente estiver indisponível, o que exige reenvio [09:15] Diego.
- Evitar coordenação entre os dois lados, que tornaria a solução muito mais complexa [09:25] Diego.
- Seguir o padrão de mercado já conhecido pelos clientes (Stripe, GitHub) [09:25] Diego.
- Manter o time pequeno sem infraestrutura adicional [09:07] Diego.
- Permitir que o produto documente o contrato de forma clara no portal de desenvolvedores [09:26] Marcos.

## Decisão

Escolhida a opção "at-least-once com X-Event-Id para deduplicação no cliente". Larissa fechou a decisão: "At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão." [09:26] Larissa. O resumo final da reunião repetiu: idempotência por X-Event-Id, garantia at-least-once, sem objeção dos presentes [09:48] Larissa, [09:49] Diego.

O X-Event-Id é um UUID, único por evento, gerado quando o evento entra na outbox [09:25] Diego. A chave de deduplicação fica sob responsabilidade do cliente. Marcos documentará isso de forma destacada no portal de desenvolvedores [09:26] Marcos. O X-Event-Id também consta na lista de headers do request [09:44] Diego.

## Alternativas Consideradas

1. **At-least-once com X-Event-Id (escolhida).** Reenvia até confirmar; o cliente deduplica pelo identificador.
2. **Exactly-once.** Rejeitada: exigiria coordenação dos dois lados e ficaria "muito mais complexo"; at-least-once com event_id "resolve 99% dos casos" [09:25] Diego.

### Prós e contras

**At-least-once com X-Event-Id**
- Bom: simples para a plataforma e alinhada ao padrão de mercado [09:25] Diego.
- Bom: não perde evento quando a confirmação se perde.
- Ruim: o cliente precisa implementar deduplicação [09:25] Sofia.

**Exactly-once**
- Bom: o cliente não precisaria tratar duplicatas.
- Ruim: coordenação dos dois lados e complexidade muito maior [09:25] Diego.

## Consequências

### Positivas

- Contrato simples do lado da plataforma, sem coordenação com o cliente [09:25] Diego.
- Alinhamento a práticas conhecidas no mercado [09:25] Diego.
- Cada evento tem identificador estável e único para o cliente correlacionar [09:25] Diego.

### Negativas

- O cliente deve estar preparado para receber o mesmo evento duas vezes e deduplicar [09:24] Diego.
- A responsabilidade é transferida ao cliente [09:25] Sofia, e o contrato depende de boa documentação no portal [09:26] Marcos.

### Trade-off

Aceita-se transferir ao cliente a obrigação de deduplicação em troca de uma plataforma mais simples, sem a coordenação de duas pontas que o exactly-once exigiria [09:25] Diego, [09:25] Sofia.

### Questões em aberto

- O replay manual da DLQ reaproveita o mesmo X-Event-Id do evento original? A transcrição não define isso. [PRECISA DE INPUT: definir se o replay reutiliza o X-Event-Id original ou gera um novo; relacionado a [09:18] Diego]

## Referências

- docs/context/TRANSCRICAO.md (trechos [09:24] a [09:26], [09:44], [09:48])
- prisma/schema.prisma:26 (padrão de PK UUID CHAR(36) do projeto) [09:51] Larissa
- package.json:32 (dependência uuid 11.0.3 já presente)
