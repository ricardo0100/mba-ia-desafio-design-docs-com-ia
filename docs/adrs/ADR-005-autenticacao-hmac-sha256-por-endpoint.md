# ADR-005: Assinatura HMAC-SHA256 com secret única por endpoint e rotação com grace period de 24h

**Data da decisão:** reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data de calendário)  
**Decisores:** Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. Segurança)  
**ADRs relacionados:**

- Relacionado a: [ADR-006](ADR-006-contrato-http-do-webhook.md) — Contrato HTTP do webhook (payload enxuto, headers e timeout de 10s)

> **Nota:** o módulo WEBHOOKS é **planejado** e ainda não existe no código. Afirmações sobre a reunião citam `[hh:mm] Nome` de [`TRANSCRICAO.md`](../../TRANSCRICAO.md); caminhos de arquivo citados existem no repositório, salvo quando marcados como "(planejado)".

## Status

Aceito. Decidido na reunião técnica: "Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h" [09:22] Sofia. A decisão foi reafirmada no resumo final [09:48] Larissa.

## Contexto

O módulo WEBHOOKS é PLANEJADO e ainda não existe no código. Ele vai expor eventos com dados de pedidos a endpoints fora da infraestrutura da empresa, e o cliente precisa validar que a requisição veio da plataforma e que o payload não foi adulterado no caminho [09:19] Sofia.

A secret é compartilhada entre a plataforma e o cliente, e o cliente verifica a assinatura do lado dele [09:20] Sofia. Há histórico de cliente que já vazou uma secret em log da própria aplicação [09:22] Diego, o que motiva limitar o alcance de um vazamento e permitir troca de secret sem interromper o cliente.

A configuração de cada webhook guarda url, secret, customer_id e estado ativo [09:21] Bruno, confirmado por [09:21] Sofia. A secret é gerada pela plataforma e devolvida na criação do webhook [09:31] Marcos. O customer_id vem no body ou no path, não do JWT, porque o JWT atual representa o usuário operador e não o cliente [09:32] Larissa, [09:32] Bruno.

### Questões em aberto

- Como a secret é armazenada em repouso (texto claro ou cifrada)? A transcrição não define.
- Qual mecanismo faz a secret antiga deixar de valer após 24h? A transcrição só diz que "a antiga morre" [09:21] Sofia.
- O algoritmo de geração da secret não foi definido; Sofia pretende revisá-lo com calma antes do deploy [09:46] Sofia.

## Direcionadores da Decisão

- Permitir que o cliente valide origem e integridade do payload [09:19] Sofia.
- Limitar o impacto de vazamento de uma secret a um único endpoint: "senão se vaza uma, vaza tudo" [09:21] Sofia.
- Usar padrão de mercado com bibliotecas amplamente disponíveis: "todo cliente sério tem biblioteca pra isso" [09:20] Sofia.
- Dar ao cliente tempo para migrar seus sistemas ao trocar a secret [09:21] Sofia.
- Reduzir o risco de vazamento em log, já ocorrido com um cliente [09:22] Diego.

## Alternativas Consideradas

1. HMAC-SHA256 sobre o corpo, secret única por endpoint, rotação com grace period de 24h (escolhida).
2. Secret global da plataforma, compartilhada por todos os endpoints (rejeitada) [09:21] Sofia.
3. Rotação sem sobreposição, em que a secret antiga deixa de valer imediatamente (não adotada; a antiga fica válida por 24h) [09:21] Sofia.

## Decisão

Opção escolhida: HMAC-SHA256 sobre o corpo da requisição, com a assinatura enviada no header X-Signature [09:20] Sofia, [09:44] Diego. Cada endpoint de webhook tem uma secret única, gerada pela plataforma e devolvida na criação [09:21] Sofia, [09:31] Marcos.

A secret é rotacionável: há um endpoint de API para o cliente pedir uma nova secret; ao rotacionar, a antiga continua válida por 24 horas em paralelo e depois deixa de valer [09:21] Sofia. O header X-Timestamp com o horário do envio permite ao cliente detectar replay, se quiser [09:44] Diego.

Sofia reservou no mínimo dois dias úteis para revisar o código de segurança, em especial HMAC e geração de secret, antes do deploy [09:46] Sofia.

Fora do escopo desta decisão, por serem validação ou requisito não funcional: TLS obrigatório na URL [09:23] Sofia e limite de 64 KB de payload [09:24] Larissa. A documentação para integração pelos clientes ficará a cargo de Marcos, no portal [09:40] Marcos.

## Prós e Contras das Opções

**Opção 1: HMAC-SHA256, secret por endpoint, rotação com grace period**
- Bom: vazamento fica contido em um endpoint [09:21] Sofia.
- Bom: padrão de mercado, de fácil verificação pelo cliente [09:20] Sofia.
- Bom: rotação sem interrupção, com tempo de migração [09:21] Sofia.
- Ruim: o cliente precisa aceitar duas secrets durante a janela, e o worker precisa assinar com a secret vigente (inferência do ADR potencial; a reunião não discutiu explicitamente).

**Opção 2: Secret global da plataforma**
- Bom: modelo mais simples (sem discussão na reunião; sem evidência adicional).
- Ruim: vazamento de uma secret compromete todos os clientes [09:21] Sofia.

**Opção 3: Rotação sem sobreposição**
- Bom: sem janela com duas secrets válidas (sem evidência na transcrição).
- Ruim: o cliente não teria tempo de migrar seus sistemas [09:21] Sofia.

## Consequências

### Positivas

- Cliente consegue verificar autenticidade e integridade de cada entrega [09:19] Sofia.
- Vazamento de secret afeta somente o endpoint correspondente [09:21] Sofia.
- Cliente rotaciona a secret por conta própria, pela API, com 24h de convivência [09:21] Sofia.

### Negativas

- Durante a janela de 24h existem duas secrets válidas para o mesmo endpoint, aumentando a complexidade de armazenamento e de verificação (inferência do ADR potencial).
- Armazenamento em repouso e expiração da secret antiga seguem sem definição, e o CRUD de configuração aceita qualquer role autenticada por enquanto, com possível endurecimento futuro [09:37] Sofia.
- A lista de redaction do logger não cobre o campo secret; isso é ponto de atenção a avaliar na implementação, dado o histórico de vazamento em log [09:22] Diego.
- O prazo inclui revisão de segurança de dois dias úteis antes do deploy [09:46] Sofia.

### Trade-off

A decisão troca simplicidade operacional (uma secret global, sem rotação) por segurança e isolamento (uma secret por endpoint, com rotação sobreposta), ao custo de mais estado a gerenciar na plataforma e de mais cuidado do cliente na verificação durante a janela de 24h.

## Referências

- Transcrição: `docs/context/TRANSCRICAO.md` (trechos [09:19] a [09:22], [09:31] a [09:32], [09:44], [09:46])
- `src/shared/logger/index.ts` (lista de redaction de segredos, existente)
- `src/middlewares/auth.middleware.ts` (JWT sem customer_id, existente)
- `src/config/env.ts` (padrão de configuração validada, existente)
- `src/modules/webhooks/` (PLANEJADO, ainda não existe)
