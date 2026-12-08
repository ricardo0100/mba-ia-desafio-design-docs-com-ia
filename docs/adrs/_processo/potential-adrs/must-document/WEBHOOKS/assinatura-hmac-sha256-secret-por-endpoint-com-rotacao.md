# ADR Potencial: Assinatura HMAC-SHA256, secret única por endpoint e rotação com grace period de 24h

**Módulo**: WEBHOOKS
**Categoria**: Segurança
**Prioridade**: Must Document (Score: 130)
**Data de Identificação**: 2026-12-07

> Módulo PLANEJADO: evidência da transcrição e de arquivos reais. Sem histórico git relevante.

---

## O que foi identificado

Como os eventos expõem dados de pedidos a um endpoint fora da infraestrutura, o cliente precisa validar a origem e a integridade do payload [09:19] Sofia. A decisão: HMAC-SHA256 sobre o corpo da requisição, assinatura no header `X-Signature` [09:20] Sofia, [09:22] Sofia. Cada endpoint de webhook tem uma secret única, não global, "senão se vaza uma, vaza tudo" [09:21] Sofia. A secret é gerada pela plataforma e devolvida na criação [09:31] Marcos. Há endpoint para o cliente pedir nova secret pela API; ao rotacionar, a antiga continua válida por 24 horas em paralelo e depois deixa de valer [09:21] Sofia. Diego lembrou de cliente que já vazou secret em log de aplicação [09:22] Diego. A tabela de configuração guarda url, secret, customer_id e estado ativo [09:21] Bruno, [09:21] Sofia. Sofia quer revisar HMAC e geração de secret por, no mínimo, dois dias úteis antes do deploy [09:46] Sofia.

## Por que isso merece um ADR

- **Impacto**: define o modelo de confiança com clientes externos e o formato de armazenamento de segredos.
- **Trade-offs**: secret por endpoint e rotação com sobreposição elevam a segurança, mas exigem que o worker assine com a secret vigente e que clientes validem com duas secrets durante a janela.
- **Complexidade**: média (armazenar duas secrets com validade, endpoint de rotação).
- **Conhecimento da equipe**: contrato público com clientes; Marcos documentará no portal [09:40] Marcos.
- **Implicações futuras**: endurecer autorização do CRUD "mais pra frente" [09:37] Sofia.

## Evidência encontrada

### Arquivos-chave (reais)
- [`src/shared/logger/index.ts`](../../../../../../src/shared/logger/index.ts) - Pino com redaction de segredos (authorization, cookie, password, passwordHash, token, accessToken). Ponto de atenção: a lista de redaction não cobre campos como `secret`; a avaliar ao implementar.
- [`src/config/env.ts`](../../../../../../src/config/env.ts) - padrão de configuração validada com Zod.
- [`src/middlewares/auth.middleware.ts`](../../../../../../src/middlewares/auth.middleware.ts) - JWT carrega `sub/email/role`, sem `customerId`; por isso o `customer_id` vem no body ou no path, e não do JWT [09:32] Larissa, [09:32] Bruno.

### Alternativas discutidas na reunião
- **Secret global da plataforma**: rejeitada; vazamento de uma comprometeria todos [09:21] Sofia.
- **Rotação sem sobreposição**: não adotada; a antiga fica válida 24 h para migração do cliente [09:21] Sofia.
- Validar `https` na URL (TLS obrigatório) e limite de 64 KB foram tratados como validação/requisito não funcional, não como decisão arquitetural [09:23] Sofia, [09:24] Larissa.

### Análise de impacto
- Introdução: não implementada. Afeta WEBHOOKS, DATA, HTTP-MW (autenticação do CRUD).

## Questões a responder no ADR
- Armazenamento da secret (texto claro ou cifrada): a transcrição não define; em aberto.
- Mecanismo de expiração da secret antiga após 24 h.

## ADRs potenciais relacionados
- `contrato-http-do-webhook-payload-headers-e-timeout.md`
- `entrega-at-least-once-com-x-event-id.md`

## Notas adicionais
- Nada na transcrição sobre algoritmo de geração da secret; não inferido.
