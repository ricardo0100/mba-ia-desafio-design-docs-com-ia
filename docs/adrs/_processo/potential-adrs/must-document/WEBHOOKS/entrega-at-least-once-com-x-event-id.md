# ADR Potencial: Entrega at-least-once com idempotência no cliente via `X-Event-Id`

**Módulo**: WEBHOOKS
**Categoria**: Arquitetura / Contrato de integração
**Prioridade**: Must Document (Score: 115)
**Data de Identificação**: 2026-12-07

> Módulo PLANEJADO: evidência da transcrição e de arquivos reais. Sem histórico git relevante.

---

## O que foi identificado

O sistema garante entrega at-least-once: o cliente pode receber o mesmo evento duas vezes e deve estar preparado [09:24] Diego. Para diferenciar, cada evento carrega o header `X-Event-Id`, um UUID gerado quando o evento entra na outbox, único por evento; o cliente deduplica por ele [09:25] Diego. Sofia notou que isso transfere responsabilidade ao cliente [09:25] Sofia; Diego respondeu que é o padrão de mercado (Stripe, GitHub) [09:25] Diego. Marcos documentará de forma destacada no portal de desenvolvedores [09:26] Marcos. Decisão fechada por Larissa [09:26] Larissa.

Essa semântica é consequência direta do retry e do worker: um envio pode ter sido recebido pelo cliente e a confirmação ter se perdido, gerando reenvio.

## Por que isso merece um ADR

- **Impacto**: contrato público com todos os clientes; afeta a forma como eles implementam o consumidor.
- **Trade-offs**: simplicidade para a plataforma contra obrigação de deduplicação do lado do cliente.
- **Complexidade**: baixa no servidor; o ônus está na comunicação do contrato.
- **Conhecimento da equipe**: produto e suporte precisam conhecer a semântica.
- **Implicações futuras**: mudar para outra semântica seria quebra de contrato.

## Evidência encontrada

### Arquivos-chave (reais)
- [`prisma/schema.prisma`](../../../../../../prisma/schema.prisma) - PKs UUID `CHAR(36)`; o UUID do evento seguirá o padrão do projeto [09:51] Larissa.
- [`package.json`](../../../../../../package.json) - dependência `uuid` 11.0.3 já presente.

### Alternativas discutidas na reunião
- **Exactly-once**: rejeitado; exigiria coordenação dos dois lados e ficaria "muito mais complexo"; at-least-once com event_id "resolve 99% dos casos" [09:25] Diego.

### Análise de impacto
- Introdução: não implementada. Afeta WEBHOOKS e a documentação para clientes.

## Questões a responder no ADR
- O replay da DLQ reaproveita o mesmo `X-Event-Id`? (não definido na transcrição)

## ADRs potenciais relacionados
- `politica-retry-backoff-e-dead-letter-com-replay-admin.md`
- `contrato-http-do-webhook-payload-headers-e-timeout.md`
