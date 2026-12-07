# ADR Potencial: Retry com backoff (5 tentativas, 1m/5m/30m/2h/12h) e DLQ em tabela separada com replay ADMIN

**Módulo**: WEBHOOKS (integra HTTP-MW, SHARED)
**Categoria**: Arquitetura / Confiabilidade
**Prioridade**: Must Document (Score: 125)
**Data de Identificação**: 2026-12-07

> Módulo PLANEJADO: evidência da transcrição e de arquivos reais. Sem histórico git relevante.

---

## O que foi identificado

Quando o cliente está offline, aplica-se backoff exponencial com teto de tentativas; esgotado o teto, a falha é considerada permanente e vai para a DLQ [09:15] Diego. Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h [09:17] Larissa, cobrindo quase 15 horas entre a primeira falha e a última tentativa [09:17] Diego. Marcos considerou aceitável [09:17] Marcos.

A DLQ é a tabela separada `webhook_dead_letter`, com payload, motivo da falha e timestamp; deixa a leitura da outbox principal mais limpa e serve de evidência para debug e reprocessamento [09:18] Diego. O reprocessamento é manual via `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente [09:18] Diego, [09:35] Diego. O replay exige role ADMIN, reaproveitando `requireRole` [09:36] Sofia, [09:36] Larissa, e registra em log quem o executou, para auditoria [09:36] Sofia. O CRUD de configuração aceita qualquer role autenticada por ora [09:37] Sofia. O timeout de 10 s por chamada conta como falha e dispara retry [09:42] Diego.

## Por que isso merece um ADR

- **Impacto**: define o comportamento de confiabilidade e a janela de recuperação (~15 h) prometida aos clientes; cria tabela e endpoint administrativo.
- **Trade-offs**: 5 tentativas cobrem indisponibilidades longas, ao custo de eventos atrasados por horas; DLQ em tabela própria separa o que falhou da fila ativa.
- **Complexidade**: média (agendamento do próximo retry, movimentação outbox -> DLQ -> outbox).
- **Conhecimento da equipe**: suporte e operação precisam conhecer o replay e a janela de retry.
- **Implicações futuras**: aviso por email ao cliente e rate limiting de saída ficaram fora desta fase (veja Notas).

## Evidência encontrada

### Arquivos-chave (reais)
- [`src/middlewares/auth.middleware.ts`](../../../../../src/middlewares/auth.middleware.ts) - `requireRole(...roles)` (linha ~49); hoje só usado em `GET /users/:id`, o replay seria o segundo uso.
- [`src/modules/users/user.routes.ts`](../../../../../src/modules/users/user.routes.ts) - exemplo de uso: `requireRole('ADMIN')`.
- [`src/shared/logger/index.ts`](../../../../../src/shared/logger/index.ts) - Pino, para o log de auditoria do replay.

### Alternativas discutidas na reunião
- **3 tentativas**: rejeitado; "3 é pouco", uma indisponibilidade matinal esgotaria as tentativas em 30 minutos, e já houve cliente com 2 h de manutenção [09:16] Diego (proposta de Bruno em [09:16] Bruno).
- **Retry indefinido com backoff**: rejeitado; evento ficaria pendurado para sempre se o cliente sumisse [09:15] Diego.
- **Marcar como "failed" na própria outbox** (em vez de DLQ): considerado por Larissa [09:17] Larissa; escolhida a tabela separada [09:18] Diego.

### Análise de impacto
- Introdução: não implementada. Afeta WEBHOOKS, DATA, HTTP-MW.

## Questões a responder no ADR
- Como representar a tentativa/agenda de retry (colunas) e o estado "falhou" da outbox.
- O que o replay faz com o histórico de tentativas e com o `X-Event-Id` original.

## ADRs potenciais relacionados
- `outbox-transacional-mysql-na-transacao-de-status.md`
- `entrega-at-least-once-com-x-event-id.md`
- `reuso-de-padroes-do-projeto-no-modulo-webhooks.md`

## Notas adicionais
- Fora de escopo/consequências (NÃO são decisões): email ao cliente após falhas [09:37] Larissa; rate limiting de saída, "observar e decidir depois" [09:39] Larissa; dashboard visual [09:40] Larissa.
