# ADR Potencial: Transactional Outbox no MySQL dentro da transação de `changeStatus`

**Módulo**: WEBHOOKS (integra ORDERS, DATA)
**Categoria**: Arquitetura / Infraestrutura de dados
**Prioridade**: Must Document (Score: 145)
**Data de Identificação**: 2026-12-07

> Módulo PLANEJADO: não existe em código. A evidência vem da transcrição `docs/context/TRANSCRICAO.md` e dos arquivos reais com os quais a decisão se integra. O histórico git não tem nada sobre o tema (sem enriquecimento temporal).

---

## O que foi identificado

Os clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) querem ser avisados quando o status de um pedido muda; hoje fazem polling em `GET /orders` [09:00] Marcos. Para "tempo real" aceitam menos de 10 segundos [09:02] Marcos. A reunião decidiu usar o padrão Transactional Outbox: dentro da mesma transação SQL que atualiza `orders` e `order_status_history`, insere-se uma linha em `webhook_outbox` [09:06] Diego. Se a transação commita, o evento existe; se faz rollback, o evento some junto [09:06] Diego. A falha ao inserir na outbox causa rollback da mudança de status [09:40] Bruno, e sair da transação "perde a garantia toda" [09:41] Diego.

O ponto de integração é `OrderService.changeStatus`, que abre `this.prisma.$transaction(async (tx) => ...)`. Bruno propôs `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o `tx` da transação corrente em vez de injetar um repository inteiro no `OrderService` [09:41] Bruno; Diego concordou ("função pura recebendo o tx") [09:41] Diego. O payload é gravado já renderizado (snapshot) no momento da inserção, para refletir o estado de quando o status mudou [09:52] Larissa, [09:52] Diego, [09:52] Bruno. O filtro por status de interesse de cada webhook é aplicado na inserção: se nenhum webhook do cliente quer aquele status, nada é inserido [09:34] Bruno, [09:34] Diego. A tabela terá índices em status (pendente, processando, falhou, entregue) e em `created_at` [09:08] Diego, e IDs UUID, como o resto do projeto [09:51] Larissa.

## Por que isso merece um ADR

- **Impacto**: altera a transação crítica de ORDERS e adiciona tabelas em DATA. Define a garantia central do módulo: nenhuma mudança de status sem evento correspondente.
- **Trade-offs**: ganha consistência atômica sem nova infraestrutura; paga com acoplamento de `changeStatus` à outbox (falha da outbox derruba a mudança de status) e com latência de polling (ver ADR do worker). Linhas entregues acumulam; arquivar após ~30 dias ficou fora do escopo [09:08] Diego.
- **Complexidade**: média; exige propagar o `tx` para a função de publicação.
- **Conhecimento da equipe**: quem mexer em `changeStatus` precisa saber que a inserção na outbox é parte obrigatória da transação.
- **Implicações futuras**: o snapshot evita "casos esquisitos" quando o pedido muda depois [09:52] Larissa.

## Evidência encontrada

### Arquivos-chave (reais)
- [`src/modules/orders/order.service.ts`](../../../../../../src/modules/orders/order.service.ts) - `changeStatus` (linhas ~126-175): `$transaction`, `tx.order.update`, `tx.orderStatusHistory.create`. A chamada a `publishWebhookEvent(tx, ...)` entraria após o registro de histórico.
- [`prisma/schema.prisma`](../../../../../../prisma/schema.prisma) - receberá os novos modelos (UUID, `@@map` snake_case) e nova migração em `prisma/migrations/`.
- [`docker-compose.yml`](../../../../../../docker-compose.yml) - sem mudança prevista: reuso do MySQL existente [09:07] Diego.

### Evidência de código (existente)
```ts
// src/modules/orders/order.service.ts
return this.prisma.$transaction(async (tx) => {
  ...
  await tx.order.update({ where: { id }, data: { status: to } });
  await tx.orderStatusHistory.create({ data: { orderId: id, fromStatus: from, toStatus: to, ... } });
```

### Alternativas discutidas na reunião
- **Disparo síncrono no service de orders**: rejeitado. A transação já é pesada (atualiza orders, history e estoque); uma chamada HTTP no meio faria cliente lento travar mudanças de outros pedidos, e com cliente fora do ar não se pode dar rollback na mudança de status [09:04] Bruno. Larissa concordou [09:04] Larissa; Diego: "síncrono está fora de questão" [09:06] Diego.
- **Redis Streams ou similar**: rejeitado; exigiria subir mais infraestrutura, e "Redis Cluster pra isso é overengineering" para um time pequeno [09:07] Larissa, [09:07] Diego.
- **Trigger de banco para acionar o worker**: rejeitado; trigger só executa SQL e não notifica processo externo [09:09] Diego (detalhado no ADR do worker).
- **Guardar só `order_id` e renderizar no envio**: rejeitado em favor do snapshot na inserção [09:51] Bruno, [09:52] Larissa.

### Análise de impacto
- Introdução: ainda não implementada. Git: sem histórico.
- Afeta: ORDERS, DATA, WEBHOOKS, TEST (testes ponta a ponta previstos [09:46] Larissa).

## Questões a responder no ADR
- Colunas e estados da outbox (pendente/processando/falhou/entregue) e política de índices.
- Como o `publishWebhookEvent` encontra os webhooks ativos do customer sem onerar a transação?
- Qual o custo na latência de `changeStatus`?
- Plano para crescimento da tabela (arquivamento é fora de escopo: [09:08] Diego).

## ADRs potenciais relacionados
- `worker-separado-polling-2s-ordenacao-por-order-id.md`
- `politica-retry-backoff-e-dead-letter-com-replay-admin.md`
- `contrato-http-do-webhook-payload-headers-e-timeout.md`

## Notas adicionais
- Fora de escopo/consequência: arquivamento de linhas entregues [09:08] Diego.
- Discrepância: a transcrição fala em `stock_quantity`; no código o campo é `stockQuantity` (ver mapping.md).
