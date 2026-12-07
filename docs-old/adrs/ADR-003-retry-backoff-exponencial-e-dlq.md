# ADR-003: Retry com backoff exponencial (5 retentativas) e Dead Letter Queue em tabela separada

- **Status:** Aceito
- **Data:** reunião técnica de quinta-feira, 09:00 (decidido às [09:17] e [09:18])
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma)
- **Consultados:** Bruno (Pedidos), Marcos (PM), Sofia (Segurança)

## Contexto

O endpoint do cliente pode ficar fora do ar, ficar lento ou responder com erro. Já houve cliente com indisponibilidade de duas horas por manutenção planejada ([09:16] Diego). É preciso tentar de novo sem bombardear o cliente, mas também sem deixar eventos pendurados para sempre ([09:15] Diego). Os eventos que falharem de vez precisam ficar guardados para depuração e reprocessamento ([09:18] Diego).

## Decisão

1. **Backoff exponencial com teto:** depois que a entrega inicial falha, o worker faz até **5 retentativas**, esperando **1 min, 5 min, 30 min, 2 h e 12 h** ([09:17] Diego, [09:17] Larissa).
   - A janela entre a primeira falha e a última tentativa fica perto de 15 horas ([09:17] Diego), o que Marcos considerou aceitável ([09:17]).
   - *Nota de interpretação:* a reunião diz "5 tentativas" e lista 5 intervalos. Como a soma dos intervalos (cerca de 14h36) só bate com a janela de "quase 15 horas" se houver uma espera antes de cada tentativa, lemos isso como 1 envio inicial mais 5 retentativas, num total de 6 envios.
2. **Conta como falha:** resposta sem sucesso, erro de rede ou **timeout de 10 segundos** ([09:42] Diego).
3. **DLQ em tabela separada:** quando as retentativas acabam, o evento vai para `webhook_dead_letter`, com o payload, o motivo da falha e o timestamp ([09:18] Diego).
4. **Reprocessamento manual:** pelo endpoint administrativo `POST /admin/webhooks/dead-letter/:id/replay`, que devolve o evento à outbox como pendente ([09:18] Diego). O endpoint exige role `ADMIN` e registra quem fez o replay ([09:36] Sofia), reaproveitando `requireRole` ([ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)).

## Alternativas consideradas

### A1. Retry indefinido com backoff, descartada

- **Prós:** nenhum evento é abandonado.
- **Contras:** se o cliente sumiu, o evento fica pendurado para sempre e ocupa a outbox ([09:15] Diego).

### A2. Só 3 tentativas, descartada

- **Prós:** mais agressivo; falha detectada mais cedo ([09:16] Bruno).
- **Contras:** as tentativas se esgotariam em cerca de 30 minutos, e uma manutenção comum de 2h já levaria à perda ([09:16] Diego).

### A3. Marcar como `failed` na própria outbox, em vez de usar tabela de DLQ, descartada

- **Prós:** uma tabela a menos.
- **Contras:** mistura eventos ativos com eventos mortos e piora a leitura da outbox. A tabela separada é mais limpa e serve de evidência para depuração ([09:18] Diego).

## Consequências

### Positivas

- Cobre indisponibilidades de várias horas, incluindo manutenções planejadas.
- Cada evento tem fim garantido: entregue ou na DLQ.
- A DLQ preserva a evidência (payload e motivo) e permite reprocessar com auditoria.
- A outbox continua enxuta, só com eventos em trânsito.

### Negativas

- A meta de menos de 10s ([09:02] Marcos) vale só para a primeira tentativa. Qualquer evento que entre em retry chega com pelo menos 1 minuto de atraso.
- O cliente pode receber um evento com até cerca de 15h de atraso, e vai precisar lidar com eventos antigos e duplicados ([ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)).
- O replay é manual: não há reprocessamento automático da DLQ.
- O cliente não é avisado quando o webhook entra em falha. O alerta por e-mail foi **adiado para uma próxima fase** ([09:37] Larissa).
- Não há limite de envio por cliente. Rate limiting ficou como ponto **em aberto** ([09:39] Larissa).

### Trade-off

A política equilibra resiliência (uma janela de cerca de 15h) com finitude (sem eventos eternos). Em troca, aceita-se intervenção manual nos casos que chegam à DLQ.

## Referências

- Transcrição: [09:14]–[09:19], [09:35]–[09:36], [09:37]–[09:39], [09:42]
- Relacionados: [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)
