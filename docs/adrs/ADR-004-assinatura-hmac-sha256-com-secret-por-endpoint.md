# ADR-004: Autenticação das entregas com HMAC-SHA256 e secret por endpoint, rotacionável

- **Status:** Aceito
- **Data:** reunião técnica de quinta-feira, 09:00 (decidido às [09:22])
- **Decisores:** Sofia (Segurança), Larissa (Tech Lead)
- **Consultados:** Bruno (Pedidos), Diego (Plataforma)

## Contexto

Os webhooks enviam dados de pedidos para endpoints fora da nossa infraestrutura, e só no sentido de saída ([09:02] Marcos, [09:03] Sofia). O cliente precisa confirmar duas coisas: que a requisição veio de nós (autenticidade) e que o payload não foi alterado no caminho (integridade) ([09:19] Sofia).

Já houve um cliente que vazou uma secret em log da própria aplicação ([09:22] Diego). O logger atual (`src/shared/logger/index.ts`) mascara `authorization`, `password` e `token`, mas não tem regra para secrets de webhook.

## Decisão

1. **HMAC-SHA256 calculado sobre o corpo da requisição**, enviado no header `X-Signature` ([09:20] Sofia, [09:22] Sofia). É o padrão de mercado e há biblioteca disponível para os clientes ([09:20] Sofia).
2. **Uma secret única por endpoint de webhook**, nunca uma secret global da plataforma ([09:21] Sofia). Ela fica junto com a configuração (`url`, `secret`, `customer_id`, estado ativo) ([09:21] Bruno, [09:21] Sofia).
3. **A secret é gerada pelo sistema** e devolvida ao cliente na criação do webhook ([09:31] Marcos).
4. **Rotação pela API:** o cliente pede uma secret nova. A anterior continua válida em paralelo por **24 horas** e depois é invalidada ([09:21] Sofia).
5. **Só HTTPS:** URLs `http` são recusadas com erro de validação no schema Zod. Isso é validação, não decisão arquitetural ([09:23] Sofia).
6. A implementação de HMAC e de geração de secret passa por **revisão da Segurança** (pelo menos 2 dias úteis) antes do deploy ([09:46] Sofia).

## Alternativas consideradas

### A1. Secret global da plataforma, descartada

- **Prós:** gestão trivial: uma secret só.
- **Contras:** se ela vaza, todos os clientes ficam comprometidos ("se vaza uma, vaza tudo", [09:21] Sofia).

### A2. Secret fixa, sem rotação ou com troca imediata, descartada

- **Prós:** implementação mais simples.
- **Contras:**
  - Sem rotação, uma secret vazada não tem remédio.
  - Com troca imediata, o cliente perderia entregas enquanto atualiza os próprios sistemas.
  - O período de 24h existe para ele ter tempo de migrar ([09:21] Sofia).

## Consequências

### Positivas

- O cliente valida origem e integridade com uma biblioteca padrão.
- Um vazamento atinge um único endpoint e se resolve com rotação, sem indisponibilidade.
- HTTPS obrigatório protege a confidencialidade no transporte.

### Negativas

- A secret precisa ficar **recuperável** no banco, porque é necessária para calcular o HMAC. Não dá para guardá-la só como hash. A forma de proteção em repouso não foi definida na reunião e fica para a revisão de segurança ([09:46] Sofia).
- Durante as 24h de transição existem duas secrets válidas, o que complica o modelo de dados e a assinatura.
- A secret nunca pode ir para os logs. Os novos campos sensíveis precisam ser mascarados ([09:22] Diego).
- A validação da assinatura fica a cargo do cliente.

### Trade-off

Aceita-se mais complexidade (secret por endpoint, rotação com dois valores válidos, cuidado com armazenamento e logs) para reduzir o raio de impacto de um vazamento e manter a integração do cliente estável durante a troca.

## Referências

- Transcrição: [09:19]–[09:23], [09:31], [09:44], [09:46]
- Código: `src/shared/logger/index.ts` (regras de mascaramento), `src/middlewares/validate.middleware.ts` (validação Zod)
- Relacionados: [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)
