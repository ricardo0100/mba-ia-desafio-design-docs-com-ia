# ADR-003: Política de retry com backoff, dead-letter em tabela separada e replay administrativo

**Data da decisão:** reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data de calendário)  
**Decisores:** Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. Segurança)  
**ADRs relacionados:**

- Depende de: [ADR-001](ADR-001-outbox-no-mysql.md) — Outbox transacional no MySQL dentro da transação de mudança de status
- Depende de: [ADR-002](ADR-002-worker-separado-em-polling.md) — Worker em processo separado com polling de 2s e ordenação por order_id (single-worker)
- Usado por: [ADR-004](ADR-004-entrega-at-least-once-com-x-event-id.md) — Entrega at-least-once com idempotência no cliente via X-Event-Id

> **Nota:** o módulo WEBHOOKS é **planejado** e ainda não existe no código. Afirmações sobre a reunião citam `[hh:mm] Nome` de [`TRANSCRICAO.md`](../../TRANSCRICAO.md); caminhos de arquivo citados existem no repositório, salvo quando marcados como "(planejado)".

## Status

Aceito. Decidido na reunião técnica: "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h" [09:17] Larissa. A semântica de contagem de tentativas descrita em "Decisão" é uma interpretação, pendente de confirmação na revisão do RFC.

## Contexto

O módulo de webhooks enviará eventos de pedidos a endpoints de clientes fora da nossa infraestrutura. Quando o cliente está offline, a pergunta posta foi o que fazer [09:14] Larissa. A proposta foi backoff exponencial com teto de tentativas, considerando falha permanente após o teto e movendo o evento para a DLQ [09:15] Diego.

O motivo do teto: retry indefinido deixaria o evento "pendurado pra sempre se o cliente sumiu" [09:15] Diego. O motivo de não ser um número baixo: com 3 tentativas, uma indisponibilidade matinal esgotaria as retentativas em cerca de 30 minutos, e já houve cliente com duas horas de indisponibilidade em manutenção planejada [09:16] Diego. Uma chamada HTTP que não responde em 10 s também conta como falha e vai para retry [09:42] Diego.

Para o que esgota as tentativas, a questão foi usar uma tabela separada ou marcar como "failed" na própria outbox [09:17] Larissa.

## Decisão

Decidido o seguinte:

1. **Retry com backoff.** Progressão de 1 min, 5 min, 30 min, 2 h e 12 h [09:17] Diego, [09:17] Larissa. Marcos considerou aceitável a janela de quase 15 horas [09:17] Marcos. Resumo final: "backoff exponencial 1m/5m/30m/2h/12h, total 5 tentativas, depois DLQ persistida em tabela separada" [09:48] Larissa, sem objeção [09:49] Diego, [09:49] Bruno.
2. **Semântica de contagem (interpretação derivada da aritmética).** A progressão tem 5 intervalos, contados a partir da primeira falha. A soma é 1 + 5 + 30 + 120 + 720 = 876 min, cerca de 14,6 h, o que bate com "quase 15 horas entre primeira falha e última tentativa" [09:17] Diego. Logo, "5 tentativas" é lido como **envio inicial + 5 retentativas = 6 chamadas HTTP por evento**; só depois da falha da 5ª retentativa o evento vai para a DLQ. A transcrição não afirma isso com essas palavras: trata-se de interpretação derivada dessa conta, **a confirmar na revisão do RFC** (sessão de revisão do design anunciada em [09:50] Larissa).
3. **DLQ em tabela separada**, chamada `webhook_dead_letter` (nome proposto na reunião [09:18] Diego), com payload, motivo da falha e timestamp. Justificativa: leitura mais limpa da outbox principal e evidência para debug e reprocessamento [09:18] Diego.
4. **Replay manual** por endpoint administrativo que recoloca o evento na outbox como pendente [09:18] Diego, [09:35] Diego (rota proposta: `POST /admin/webhooks/dead-letter/:id/replay`).
5. **Autorização e auditoria do replay.** Exige role ADMIN, reaproveitando o `requireRole` existente [09:36] Larissa, e registra em log quem executou o replay, para auditoria [09:36] Sofia. A justificativa de segurança: mexer na fila de entrega "não é coisa de operador" [09:36] Sofia. O CRUD de configuração aceita qualquer role autenticada por ora [09:37] Sofia.

### Questões em aberto

- O replay reaproveita o X-Event-Id original ou gera um novo? A transcrição não trata do assunto, e isso afeta a deduplicação do cliente descrita em [09:25] Diego.
- O que o replay faz com o histórico de tentativas do evento (zera, preserva ou acumula)?
- Como representar a agenda do próximo retry e o estado "falhou" na outbox; a modelagem de colunas não foi discutida.
- Confirmação da semântica de 6 chamadas HTTP (item 2) na revisão do RFC.
- Enquanto um evento de um pedido aguarda retry, os eventos seguintes do mesmo pedido são retidos ou enviados normalmente? A reunião não discutiu. Reter preserva a ordem por `order_id` ([ADR-002](ADR-002-worker-separado-em-polling.md)), mas trava o pedido durante o backoff (até ~14,6 h no pior caso); enviar normalmente mantém a latência, mas entrega fora de ordem (ver Consequências negativas).

## Alternativas Consideradas

1. **5 tentativas com backoff 1m/5m/30m/2h/12h e DLQ em tabela separada (escolhida).**
2. **3 tentativas**, proposta mais agressiva por Bruno [09:16] Bruno. Rejeitada: "3 é pouco" [09:16] Diego.
3. **Retry indefinido com backoff.** Defendido por "algumas pessoas" segundo Diego, mas rejeitado por deixar evento pendurado se o cliente sumir [09:15] Diego.

Também foi considerado marcar o evento como "failed" na própria outbox, em vez de DLQ [09:17] Larissa; a tabela separada foi a escolhida [09:18] Diego.

## Consequências

### Positivas

- Cobre indisponibilidades longas, como a manutenção planejada de 2 horas já ocorrida com um cliente [09:16] Diego, com janela total de quase 15 horas [09:17] Diego.
- O teto de tentativas evita eventos pendurados indefinidamente [09:15] Diego.
- A DLQ separada mantém a leitura da outbox principal mais limpa e serve de evidência para debug e reprocessamento [09:18] Diego.
- O replay restrito a ADMIN, com log de quem o executou, dá controle de acesso e auditoria [09:36] Sofia.

### Negativas

- Eventos de clientes indisponíveis chegam atrasados em horas, e o evento só é dado como falha permanente após cerca de 14,6 h (derivado de [09:17] Diego).
- Cada evento pode gerar até 6 chamadas HTTP ao endpoint do cliente (interpretação a confirmar), o que aumenta a carga sobre um cliente já instável.
- Mais uma tabela e um endpoint administrativo para manter, além da movimentação outbox, DLQ e outbox no replay.
- O reprocessamento da DLQ é manual: exige ação de um ADMIN [09:18] Diego.
- **Retry pode quebrar a ordem por pedido.** A ordem por `order_id` assume processamento na sequência de `created_at` [09:12] Diego. Com backoff, um evento que falhou só volta após 1 minuto ou mais [09:17] Diego, e eventos posteriores do mesmo pedido podem ser entregues antes dele (ex.: `PAID` falha e entra em retry, `SHIPPED` é entregue, `PAID` chega depois). O mesmo vale para o replay da DLQ, que recoloca um evento antigo na outbox [09:18] Diego. A reunião não discutiu esse efeito; ele foi identificado na revisão deste ADR e fica como questão em aberto.
- Os pontos em aberto acima (X-Event-Id no replay, histórico de tentativas, modelagem) ainda precisam de decisão.

**Trade-off explícito:** aceitamos atraso de entrega de até cerca de 15 horas, mais chamadas por evento e um passo manual de recuperação, em troca de tolerar indisponibilidades longas dos clientes sem reter eventos para sempre e sem poluir a outbox principal. Marcos considerou a janela aceitável [09:17] Marcos.

**Fora de escopo (não são decisões deste ADR):** aviso por email ao cliente após falhas [09:37] Larissa; rate limiting de saída, tratado como "observar e decidir depois" [09:39] Larissa; dashboard visual [09:40] Larissa.

## Referências

- `docs/context/TRANSCRICAO.md` (blocos [09:14] a [09:18], [09:35] a [09:37], [09:42], [09:48])
- `src/middlewares/auth.middleware.ts:49` (`requireRole`, existente)
- `src/modules/users/user.routes.ts:15` (uso atual de `requireRole('ADMIN')`)
- `src/shared/logger/index.ts` (Pino, existente; base para o log de auditoria do replay)
- `src/modules/webhooks/` (PLANEJADO, não existe ainda; estrutura citada em [09:27] Bruno)
