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
- `docs-old/adrs/README.md` sugere nomes `0001-...`, mas o enunciado exige `ADR-NNN-...`

## Iteração 2 — Resolução de ambiguidades

A IA listou 12 ambiguidades da transcrição e propôs opções com trade-off para cada uma. O autor validou as recomendações, registradas em `notas/mapeamento.md` (Parte D). Principal ajuste: interpretar "5 tentativas" como 5 retries após o envio inicial, porque a soma das esperas (~15h) só fecha com essa leitura.

## Iteração 3 — ADRs

Foram gerados 7 ADRs: as 6 decisões principais e 1 secundária (snapshot e filtro na inserção). Um script conferiu os timestamps citados contra a TRANSCRICAO.md, os caminhos de arquivo contra o repositório, os links entre ADRs e as seções obrigatórias.

Ajustes:
- Os caminhos que ainda não existem (`src/worker.ts`, `src/modules/webhooks/...`) foram marcados como "(novo, a criar)", para não violar o critério "nenhum arquivo citado é inexistente".
- `docs-old/adrs/README.md` sugeria o padrão `0001-...`. Foi reescrito como índice no padrão `ADR-NNN-...` exigido pelo enunciado.

## Iteração 4 — Revisão crítica do autor: meta de 10s

Pergunta do autor na revisão: "o ADR-007 garante o limite de 10s?". A resposta foi não: a latência é responsabilidade do ADR-002, e a revisão encontrou um furo que a primeira versão não registrava. Com worker único, lote ordenado por `created_at` e timeout de 10s por chamada, envios feitos um de cada vez deixam um cliente lento ou fora do ar atrasar os eventos de todos os outros clientes (ex.: 5 eventos de um cliente indisponível ≈ 50s de atraso).

Ajustes:
- ADR-002: meta de 10s restrita à "primeira tentativa com o cliente disponível"; nova consequência negativa sobre o cliente lento atrasando os outros, com mitigação marcada como escolha de implementação (paralelizar o lote, sequencial por `order_id`); pior caso de ~11s registrado.
- ADR-003: explicitado que as retentativas ficam fora da meta de 10s.
- Pendente para os próximos documentos: o risco entra no PRD e no RFC, e a mitigação é detalhada no FDD.

## Iteração 5 — Mitigação do cliente lento e ordem com retentativa

O autor pediu uma solução para o cliente lento atrasando os outros. A IA comparou 5 opções contra as restrições da reunião (worker único, polling de 2s, timeout de 10s, ordem por pedido, nenhuma infraestrutura nova):
- paralelo por pedido;
- paralelo por endpoint;
- reduzir o timeout (contradiz [09:42]);
- vários workers (adiado em [09:13]);
- circuit breaker (não discutido).

Escolha do autor: paralelo por `webhook_id`, com teto de concorrência e envio sequencial dentro de cada endpoint. Isso isola os clientes e garante no máximo 1 requisição por vez para cada endpoint.

Achado novo na mesma análise: a retentativa quebra a ordem por pedido (um evento reagendado pode chegar depois do seguinte). Escolha do autor: aceitar e documentar, já que o cliente reconcilia por `from_status`, `to_status` e `timestamp`. O ponto vai como questão em aberto para o RFC.

Ajustes no ADR-002:
- mitigação trocada de "por `order_id`" para "por `webhook_id`", com as alternativas descartadas;
- nova limitação de ordem com retentativa;
- decisão 4 restringida a "entregas sem falha".

Pendente: o RFC deve incluir a questão em aberto da ordem com retentativa; o FDD deve detalhar o algoritmo, o teto de concorrência e o tamanho do lote.

## Iteração 6 — RFC

Q9 confirmada pelo autor: o evento de criação do pedido fica fora do escopo.

RFC gerado em nível de arquitetura (~1.900 palavras, dentro de 2 a 4 páginas), com:
- 7 alternativas descartadas, cada uma com trade-off e timestamp;
- 8 questões em aberto: 5 da reunião (Q1–Q5) e 3 surgidas na análise (Q6–Q8), separadas para não atribuir à reunião o que ela não disse;
- tabela "Garantias e limites", que deixa explícito o escopo real da meta de 10s e da ordem por pedido.

Payloads, códigos de status e erros ficaram fora do RFC e foram para o FDD, para não duplicar conteúdo. Um script validou todos os pares `[hh:mm] Nome` contra a transcrição, os caminhos de arquivo e os links para os ADRs.

Para revisão do autor: probabilidade e impacto dos riscos foram atribuídos pela IA, porque a reunião não deu essas notas.

## Iteração 7 — FDD

Antes do FDD, o autor perguntou se o reprocessamento manual estava no escopo. Estava ([09:18] Diego, [09:36] Sofia), mas a reunião não detalhou 5 pontos. O autor aprovou as recomendações:
- o replay zera o contador de tentativas;
- o `eventId` é mantido;
- a linha da DLQ é marcada, não apagada;
- a auditoria é feita por log Pino + `replayedById`;
- replay para endpoint inativo é recusado.

FDD gerado com cerca de 5.500 palavras:
- 6 fluxos;
- 8 contratos (7 endpoints + a requisição outbound) com request, response e status codes;
- 12 códigos `WEBHOOK_*`, separados entre erros de API e códigos internos de entrega;
- 15 critérios de aceite técnicos;
- seção de integração com 20 arquivos reais.

Toda escolha não decidida na reunião ficou marcada com [ESCOLHA].

Problemas encontrados durante a geração e corrigidos no próprio documento:
- **`WEBHOOK_INVALID_URL` vs validação Zod:** a Sofia disse que a regra de HTTPS fica no schema Zod ([09:23]), mas o `validate` middleware converte qualquer `ZodError` em `VALIDATION_ERROR`. Para não contradizer a reunião nem alterar o middleware, o código `WEBHOOK_INVALID_URL` vai em `details[].message`.
- **Payload de 64 KB:** rejeitar na inserção faria a transação de `changeStatus` dar rollback, e um pedido deixaria de mudar de status por causa de um webhook. A rejeição foi movida para o worker (direto para a DLQ).
- **Rotação de secret em webhook outbound:** "a antiga fica válida por 24h" só funciona se o envio levar as duas assinaturas, porque é o cliente quem valida. Daí `X-Signature` com dois valores durante a rotação.
- **Risco novo, SSRF:** não foi discutido na reunião. Entrou só como item para a revisão de segurança, sem inventar requisito.

## Iteração 8 — PRD

O autor pediu o PRD direto, sem entrevista, para revisar depois. Padrões adotados: autor Ricardo, Marcos como dono do produto, as 12 seções do enunciado e só as metas numéricas citadas na reunião.

Conteúdo:
- 16 requisitos funcionais e 11 não funcionais, cada um com timestamp;
- 5 objetivos: 4 com meta quantitativa (p95 < 10s, 3/3 clientes, 3 sprints, 100% dos eventos entregues ou na DLQ). A redução de polling ficou com "meta a definir", porque a reunião não deu número;
- 9 itens fora de escopo com fonte;
- 7 riscos com probabilidade, impacto e mitigação;
- 11 critérios de aceitação no formato Dado/Quando/Então.

Para manter a fronteira entre os documentos, o PRD descreve o comportamento em linguagem de produto (sem headers, códigos de erro nem tabelas) e aponta para os ADRs e para o FDD quando o leitor precisa do detalhe.

## Iteração 9 — Tracker

O tracker foi montado varrendo seção por seção os 10 documentos, depois validado por script:
- todo par `[hh:mm] Nome` existe literalmente na transcrição;
- todo caminho com Fonte `CODIGO` existe no repositório;
- os 73 IDs explícitos do PRD e do FDD (FR, NFR, AC, CONTRATO, FLUXO, CA, OBJ) têm linha no tracker;
- não há IDs duplicados.

Itens que o autor preencheu (escolhas de implementação ou interpretações) ficaram com o marcador `[ESCOLHA]` no conteúdo, apontando a fala ou o arquivo que serviu de base. Isso evita apresentar como decisão da reunião o que não foi dito nela.

## Iteração 10 — Validação final contra o enunciado

Um script verificou cada critério de aceite (seções, contagens mínimas, formato dos ADRs, cabeçalho do tracker, prompts do README, código intocado). Todos passaram. O único "[FALHA]" foi um falso negativo do próprio script, que cortava a seção da matriz no subtítulo "### 7.1".

Revisão manual: o autor perguntou se o enunciado permitia as escolhas marcadas com [ESCOLHA]. Conclusão: sim, desde que tenham origem identificável e não se passem por decisão da reunião. O enunciado exige um FDD acionável, mais detalhado que a reunião, e admite decisões secundárias no FDD e alternativas "plausíveis" nos ADRs. As escolhas foram classificadas por risco (detalhe de implementação < resolução de contradição < decisão nova de comportamento).

Ajustes aplicados:
- **Datas:** os documentos estavam datados de 2026-12-06, depois do prazo de "fim de novembro" citado no próprio PRD, e a transcrição não informa a data. Os metadados passaram a dizer "Semana da reunião técnica (a transcrição não informa a data)", e os exemplos JSON do FDD ganharam uma data neutra.
- **README:** novo parágrafo explicando a convenção [ESCOLHA] e o motivo dela.
- **Soft delete:** deixou de aparecer como fato no FDD e virou proposta a validar, como nova questão em aberto Q9 no RFC, com linha no tracker.
