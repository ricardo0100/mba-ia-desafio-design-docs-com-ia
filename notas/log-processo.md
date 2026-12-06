# Log do processo (insumo para o README)

## Iteração 1 — Mapeamento (código + transcrição)

Prompt usado (Claude Code, com acesso ao repositório):

```
Faça o mapeamento do código e da transcrição.
Código: levante caminhos reais de estrutura modular, máquina de estados, transação do changeStatus,
classes/códigos de erro, requireRole, error middleware, logger Pino e schema Prisma.
Transcrição: extraia em tabelas, sempre com [hh:mm] Nome: decisões fechadas (com alternativas descartadas),
requisitos funcionais, não funcionais/restrições, itens descartados, adiados e questões em aberto.
Marque ambiguidades em vez de preencher lacunas.
```

Resultado: `notas/mapeamento.md`. 6 decisões principais, 15 RFs, 13 RNFs, 16 itens fora de escopo, 5 questões em aberto, 12 ambiguidades.

Achados que exigiram cuidado:
- customer_id **não** vem do JWT: Marcos sugeriu e Larissa corrigiu ([09:32])
- "5 tentativas" com 5 intervalos de backoff é ambíguo
- `NotFoundError` tem código fixo `NOT_FOUND`, então `WEBHOOK_NOT_FOUND` exige classe nova
- `secret` não está nos redact paths do Pino
- `docs/adrs/README.md` sugere nomes `0001-...`, mas o enunciado exige `ADR-NNN-...`
