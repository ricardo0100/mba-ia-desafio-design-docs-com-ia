# ADR Potencial: Worker em processo separado, polling de 2s e ordenação por `order_id` (single-worker)

**Módulo**: WEBHOOKS (integra APP, CONFIG, INFRA)
**Categoria**: Arquitetura
**Prioridade**: Must Document (Score: 135)
**Data de Identificação**: 2026-12-07

> Módulo PLANEJADO: evidência da transcrição `docs/context/TRANSCRICAO.md` e de arquivos reais. Sem histórico git relevante.

---

## O que foi identificado

O worker que lê a `webhook_outbox` e faz as chamadas HTTP roda em loop de polling a cada 2 segundos, buscando os eventos pendentes mais antigos em lote pequeno, processando e marcando [09:09] Diego [09:08] Diego. Larissa registrou: latência mínima de 2 s no pior caso, aceita [09:10] Larissa; Marcos confirmou que 2 s serve [09:10] Marcos (requisito: abaixo de 10 s [09:02] Marcos).

O worker deve ser um processo separado da API, "senão se a API reinicia, perde o worker" [09:11] Diego. Nova entry-point `src/worker.ts` (análoga a `src/server.ts`) e script `npm run worker` [09:11] Larissa; a lógica fica em `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts` [09:28] Bruno. Mesmo banco e mesma stack [09:11] Diego, mas com `PrismaClient` próprio, pois "PrismaClient é por processo", usando a mesma `DATABASE_URL` [09:30] Bruno.

Ordenação: com um único worker, o processamento segue `created_at` da outbox, logo o cliente recebe em ordem por pedido [09:12] Diego. Foi documentada como limitação conhecida: sem garantia de ordenação global, apenas por `order_id` e enquanto houver um único worker [09:13] Larissa. Marcos: clientes nunca pediram ordenação global [09:14] Marcos.

## Por que isso merece um ADR

- **Impacto**: introduz o segundo processo do sistema (hoje só há `src/server.ts`), com implicações de deploy, ciclo de vida e conexões de banco.
- **Trade-offs**: simplicidade e latência previsível (<= ~2 s de polling) contra ausência de escala horizontal e de ordenação global.
- **Complexidade**: moderada (novo entry-point, shutdown, segundo pool Prisma).
- **Conhecimento da equipe**: operação precisa saber que subir mais de um worker quebra a garantia de ordem.
- **Implicações futuras**: escala futura via partição por `order_id` ou lock pessimista, tratada como "problema do futuro" [09:13] Diego.

## Evidência encontrada

### Arquivos-chave (reais)
- [`src/server.ts`](../../../../../../src/server.ts) - modelo do novo `src/worker.ts` (bootstrap, graceful shutdown SIGINT/SIGTERM) [09:11] Larissa.
- [`src/config/database.ts`](../../../../../../src/config/database.ts) - singleton `PrismaClient`; o worker terá instância própria [09:30] Bruno.
- [`src/config/env.ts`](../../../../../../src/config/env.ts) - `DATABASE_URL` reutilizada.
- [`package.json`](../../../../../../package.json) - receberá o script `worker`.

### Alternativas discutidas na reunião
- **Trigger de banco / notificação reativa**: rejeitado; MySQL não tem LISTEN/NOTIFY como o Postgres, e trigger só executa SQL, sem notificar processo externo; teria de "improvisar" escrevendo em arquivo ou chamando endpoint [09:09] Diego. Polling de 2 s atende "abaixo de 10 segundos" [09:09] Diego.
- **Worker dentro da instância da API**: rejeitado [09:11] Diego.
- **Múltiplos workers em paralelo**: adiado; perderia a ordenação [09:12] Diego.

### Análise de impacto
- Introdução: não implementada. Afeta APP, CONFIG, INFRA, WEBHOOKS.

## Questões a responder no ADR
- Tamanho do lote e como evitar que dois processos peguem o mesmo evento (estado "processando").
- Comportamento no shutdown e recuperação de eventos "processando" órfãos.

## ADRs potenciais relacionados
- `outbox-transacional-mysql-na-transacao-de-status.md`
- `politica-retry-backoff-e-dead-letter-com-replay-admin.md`

## Notas adicionais
- Fora de escopo/consequência: escalar para múltiplos workers [09:13] Diego, [09:13] Larissa. Nenhuma decisão tomada sobre isso.
