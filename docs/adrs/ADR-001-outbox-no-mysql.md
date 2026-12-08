# ADR-001: Outbox transacional no MySQL dentro da transação de mudança de status

**Data da decisão:** reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data de calendário)  
**Decisores:** Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. Segurança)  
**ADRs relacionados:**

- Usado por: [ADR-002](ADR-002-worker-separado-em-polling.md) — Worker em processo separado com polling de 2s e ordenação por order_id (single-worker)
- Usado por: [ADR-003](ADR-003-retry-com-backoff-e-dlq.md) — Política de retry com backoff, dead-letter em tabela separada e replay administrativo
- Usado por: [ADR-004](ADR-004-entrega-at-least-once-com-x-event-id.md) — Entrega at-least-once com idempotência no cliente via X-Event-Id
- Usado por: [ADR-006](ADR-006-contrato-http-do-webhook.md) — Contrato HTTP do webhook (payload enxuto, headers e timeout de 10s)
- Relacionado a: [ADR-007](ADR-007-reuso-dos-padroes-do-projeto.md) — Reuso dos padrões do projeto no módulo webhooks

> **Nota:** o módulo WEBHOOKS é **planejado** e ainda não existe no código. Afirmações sobre a reunião citam `[hh:mm] Nome` de [`TRANSCRICAO.md`](../../TRANSCRICAO.md); caminhos de arquivo citados existem no repositório, salvo quando marcados como "(planejado)".

## Status

Aceito. A decisão foi tomada na reunião: "Tá decidido então: outbox em MySQL" [09:08] Larissa, e reconfirmada no resumo final: "Padrão outbox no MySQL, transação atômica com mudança de status" [09:48] Larissa, com concordância de Diego [09:49] Diego e Bruno [09:49] Bruno.

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram para ser notificados quando o status dos seus pedidos muda; hoje consultam `GET /orders` de tempos em tempos, o que deixa a integração lenta e cara para eles [09:00] Marcos. Para esses clientes, qualquer atraso abaixo de 10 segundos já é "tempo real" [09:02] Marcos. Os webhooks são apenas de saída: a plataforma envia, os clientes só recebem [09:02] Marcos.

A primeira pergunta da reunião foi se o disparo seria síncrono no service de pedidos ou via fila/outbox [09:03] Larissa. A transação de mudança de status já é pesada: atualiza o pedido, insere no histórico de status e decrementa o estoque dos produtos [09:04] Bruno. Um HTTP dentro dela faria qualquer cliente lento travar mudanças de status de outros pedidos, e com o cliente fora do ar não seria possível dar rollback na mudança de status [09:04] Bruno.

O ponto de integração é a transação de mudança de status em `src/modules/orders/order.service.ts` (hoje abre uma transação do Prisma e grava o histórico de status). O time é pequeno, o que pesa contra infraestrutura nova [09:07] Diego.

## Decisão

Adotar o padrão Transactional Outbox no MySQL já existente. Dentro da mesma transação SQL que atualiza o pedido e o histórico de status, insere-se uma linha numa tabela de outbox com o evento; um worker separado lê essa tabela e dispara as chamadas HTTP [09:06] Diego. Se a transação principal commita, o evento foi registrado; se dá rollback, o evento some junto [09:06] Diego.

Pontos decididos:

- **Atomicidade obrigatória.** Se a inserção na outbox falhar, a mudança de status sofre rollback; não pode haver status alterado sem evento [09:40] Bruno. Sair da transação "perde a garantia toda" [09:41] Diego.
- **Interface de publicação.** O service de pedidos chama uma função que recebe o cliente de transação corrente (`publishWebhookEvent(tx, order, fromStatus, toStatus)`), em vez de receber um repository inteiro de webhook por injeção [09:41] Bruno. Diego concordou: "função pura recebendo o tx" [09:41] Diego.
- **Snapshot na inserção.** O evento guarda o payload já renderizado no momento da inserção, para refletir o estado de quando o status mudou [09:52] Larissa; Diego [09:52] Diego e Bruno [09:52] Bruno concordaram.
- **Filtro na inserção.** O filtro por status de interesse do webhook é aplicado ao inserir; se nenhum webhook do customer quer aquele status, nada é inserido [09:34] Bruno, com concordância de [09:34] Diego.
- **Modelagem.** A tabela tem índice no campo de status (pendente, processando, falhou, entregue) e em `created_at` [09:08] Diego. Os IDs são UUID, como no resto do projeto [09:51] Larissa.
- **Infraestrutura.** Reuso do MySQL existente, sem novo componente [09:07] Diego.

O `customer_id` dos webhooks é informado no body ou no path, não vem do JWT [09:32] Larissa. Isso é relevante para a resolução dos webhooks do customer no momento da inserção.

### Questões em aberto

- Quais colunas compõem a outbox além do que foi dito (status, `created_at`, payload renderizado e event_id UUID [09:25] Diego)? Nenhuma modelagem completa foi discutida.
- Como a função de publicação localiza os webhooks ativos do customer sem onerar a transação? A reunião só fixou o filtro por status [09:34] Bruno.
- Qual o custo aceitável na latência da mudança de status? Não foi medido nem discutido.

## Alternativas Consideradas

1. **Outbox transacional no MySQL (escolhida).** Ver seção Decisão.
2. **Disparo síncrono no service de pedidos (rejeitada).** Travaria mudanças de outros pedidos por causa de clientes lentos e não permitiria rollback com cliente fora do ar [09:04] Bruno. Larissa concordou [09:04] Larissa e Diego afirmou: "Síncrono está fora de questão" [09:06] Diego.
3. **Redis Streams ou similar (rejeitada).** Exigiria subir mais infraestrutura [09:07] Larissa; "Subir Redis Cluster pra isso é overengineering", pois o time é pequeno [09:07] Diego.

Variações tratadas dentro da decisão: guardar só o `order_id` e renderizar no envio foi preterido em favor do snapshot [09:51] Bruno, [09:52] Larissa. O uso de trigger de banco para acionar o worker foi descartado porque trigger só executa SQL e não notifica processo externo [09:09] Diego (detalhado no ADR do worker).

## Consequências

### Positivas

- Consistência atômica: não há inconsistência possível entre mudança de status e evento registrado [09:06] Diego.
- Nenhuma infraestrutura nova; reaproveita o MySQL existente [09:07] Diego.
- Cliente lento ou fora do ar não bloqueia nem reverte mudanças de status, porque a entrega ocorre fora da transação, em worker separado [09:04] Bruno, [09:11] Diego.
- O snapshot mantém o evento fiel ao momento da mudança, evitando "caso esquisito" se o pedido mudar depois [09:52] Larissa.
- O filtro na inserção economiza linhas na tabela [09:34] Bruno.

### Negativas

- Acoplamento: uma falha ao inserir na outbox derruba a mudança de status [09:40] Bruno. A transação crítica de pedidos passa a ter uma etapa obrigatória adicional; quem alterá-la precisa conhecer essa regra.
- A entrega depende de worker lendo a tabela, logo há latência de polling (2 segundos no pior caso, tratada no ADR do worker) [09:10] Larissa.
- A tabela cresce. Arquivar linhas entregues após cerca de 30 dias foi mencionado, mas ficou fora do escopo desta feature [09:08] Diego; não há decisão sobre o tema.
- Exige propagar o cliente de transação até a função de publicação [09:41] Bruno.

### Trade-off explícito

Aceita-se acoplar a mudança de status à gravação da outbox e conviver com a latência de polling e o crescimento da tabela, em troca de consistência atômica entre status e evento e de zero infraestrutura nova para um time pequeno [09:06] Diego, [09:07] Diego, [09:40] Bruno.

## Referências

- `docs/context/TRANSCRICAO.md` (fonte de todas as citações)
- `src/modules/orders/order.service.ts:126` (transação de mudança de status, onde a publicação seria integrada)
- `prisma/schema.prisma` (receberá os novos modelos da outbox; migração nova planejada em `prisma/migrations/`)
- `docker-compose.yml` (MySQL reaproveitado, sem mudança prevista [09:07] Diego)
- `src/modules/webhooks/` (planejado, ainda não existe) [09:27] Bruno
