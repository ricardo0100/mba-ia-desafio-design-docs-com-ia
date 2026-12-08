# Da Reunião ao Documento: Design Docs Gerados por IA

Pacote de design docs do **Sistema de Webhooks de Notificação de Pedidos** de um OMS (Order Management System), produzido com IA a partir da transcrição de uma reunião técnica e do código existente.

> O enunciado original do desafio está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia) e no histórico deste repositório (última versão no commit `f4354f9`).

## Sobre o desafio

Uma empresa opera um OMS em Node.js + TypeScript (Express, Prisma, MySQL), sem nenhum mecanismo de notificação externa. Três clientes B2B pediram para ser avisados quando o status dos pedidos muda. A arquitetura da solução foi discutida numa reunião de cerca de 55 minutos entre Tech Lead, PM, dois engenheiros e uma engenheira de segurança, mas o único registro é a transcrição literal ([`TRANSCRICAO.md`](TRANSCRICAO.md)).

A tarefa foi transformar essa conversa, junto com o código, em documentação pronta para o time começar a implementar: PRD, RFC, FDD, entre 5 e 8 ADRs e um Tracker que liga cada item à sua origem. A dificuldade não estava em escrever, e sim em **filtrar**: separar o que foi decidido do que foi descartado ou adiado, não deixar a IA inventar requisitos para preencher lacunas e manter cada documento na sua altura (o RFC propõe, os ADRs registram, o FDD detalha). O código da aplicação não foi alterado; a entrega é só documental.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
| --- | --- |
| **Claude Code** (extensão do VS Code, modelo Claude Opus 5.5) | Ferramenta principal. Leu o código e a transcrição, orquestrou os agentes do plugin, escreveu RFC, FDD, PRD e Tracker, e fez as revisões e correções que eu pedia a cada etapa |
| **Plugin `adrs-management`** (marketplace `devfullcycle/claude-mkt-place`) | Pipeline de ADRs em quatro comandos: `/adr-map` (mapeia o codebase), `/adr-identify` (encontra decisões candidatas), `/adr-generate` (gera ADRs formais em MADR) e `/adr-link` (cria relações bidirecionais) |
| **Agentes do plugin** (`adr-analyzer`, `adr-generator`, `adr-linker`) | Subagentes disparados pelos comandos. O `adr-generator` rodou em 7 instâncias paralelas, uma por ADR |
| **Scripts Python de validação** (gerados pelo Claude Code, fora do repositório) | Não são IA, mas foram a principal defesa contra alucinação: a cada documento, conferiam se todo `[hh:mm] Nome` citado existe na transcrição com aquele falante, se todo caminho de arquivo existe e se as seções obrigatórias estão presentes. O Tracker foi gerado e validado por um desses scripts |

## Workflow adotado

Segui a ordem sugerida no enunciado: **ADRs → RFC → FDD → PRD → Tracker → README**. Trabalhei em etapas curtas: a IA propunha ou gerava, eu revisava o resultado e só então commitava. São 15 commits, um por etapa ou ajuste, e o histórico mostra a evolução.

| # | Etapa | Como | Commit |
| --- | --- | --- | --- |
| 0 | Preparação | Commit do primeiro mapeamento (gerado sem contexto) e symlink [`docs/context/TRANSCRICAO.md`](docs/context/TRANSCRICAO.md) para passar a transcrição ao plugin sem tocar no original | `d68638f` |
| 1 | Mapeamento | `/adrs-management:adr-map --context-dir=docs/context` | `4cbc944` |
| 2 | ADRs potenciais | `/adrs-management:adr-identify WEBHOOKS`, com restrições adicionais no prompt | `792d61e`, `3d8a7ec` |
| 3 | ADRs formais | `/adrs-management:adr-generate WEBHOOKS --language=pt-BR --context-dir=docs/context`, com 7 agentes em paralelo | `81f8607` |
| 4 | Normalização | Renumeração `ADR-001` a `ADR-007` com `git mv`, cabeçalho padronizado e intermediários movidos para [`docs/adrs/_processo/`](docs/adrs/_processo/) | `e2fc632` |
| 5 | Revisão crítica dos ADRs | Três rodadas de ajuste a partir das minhas perguntas (ver Iterações) | `f294b9b`, `319bbe7`, `cc869e3` |
| 6 | Relações | `/adrs-management:adr-link --adrs-path=docs/adrs` | `50a1bff` |
| 7 | RFC | Estrutura proposta pela IA e aprovada antes da escrita; questões em aberto acumuladas na revisão dos ADRs | `493f5fd` |
| 8 | FDD | Antes, a IA leu os arquivos de código citados; discuti a regra para o que não foi decidido (ver Iterações) | `6005588` |
| 9 | PRD | Consolidação no nível de produto, a partir dos demais documentos | `4bc4910` |
| 10 | Tracker | Linhas montadas e validadas por script | `4d06d11` |
| 11 | README | Este documento | — |

**Como organizei a interação com a IA**

- **Um passo por vez, com o comando a rodar.** No início pedi à IA um roteiro de etapas e comandos do plugin. Em cada etapa ela executava ou me dizia o comando, e eu revisava antes do commit.
- **O plugin foi adaptado ao problema.** O `adrs-management` foi feito para documentar decisões que já estão no código, mas aqui as decisões só existiam na transcrição. A solução foi passar a transcrição como `--context-dir` e acrescentar restrições ao prompt de cada agente.
- **Validação automática depois de cada geração.** Nada era commitado sem checar citações, caminhos e seções por script.
- **Minhas perguntas viravam pontos de revisão.** Quando eu levantava uma dúvida de arquitetura, a IA analisava contra a transcrição, propunha onde e como registrar (risco, questão em aberto, sem virar decisão) e só aplicava depois da minha aprovação.

## Prompts customizados

### 1. Identificação dos ADRs (complemento ao `/adr-identify WEBHOOKS`)

O plugin procura decisões no código. Este complemento (trecho) fez ele trabalhar sobre a transcrição, com uma meta clara e uma lista explícita do que não pode virar decisão:

```text
Identify potential ADRs for the WEBHOOKS module

Additional notes:
- WEBHOOKS is a PLANNED module (see docs/adrs/mapping.md): it does not exist in code.
  Evidence must come from the meeting transcript docs/context/TRANSCRICAO.md
  (format `[hh:mm] Nome: fala`) plus the real existing files it integrates with.
  Git history has nothing for it; skip that enrichment. Cite `[hh:mm] Nome` for
  every claim; invent nothing.
- Write everything in Portuguese (pt-BR).
- Target: 5 to 8 potential ADRs total in must-document, which together must cover:
  (1) Outbox pattern in MySQL within the changeStatus transaction; (2) retry policy
  5 attempts with backoff 1m/5m/30m/2h/12h and DLQ with ADMIN replay; (3) HMAC-SHA256
  with per-endpoint secret and 24h-grace rotation; (4) at-least-once with X-Event-Id;
  (5) separate worker process with 2s polling; (6) reuse of existing project patterns
  — this one must reference real file paths.
- Each potential ADR must record the alternatives actually discussed and rejected in
  the meeting (synchronous dispatch, Redis Streams, DB trigger, 3 retries, infinite
  retry, exactly-once, global secret) with the trade-off.
- Do NOT turn discarded/postponed items into decisions (email alerts, outbound rate
  limiting, visual dashboard, multi-worker scaling, archiving delivered rows).
- customer_id comes in body/path, NOT from the JWT ([09:32] Larissa).
```

A última linha existe porque a transcrição tem uma **correção no meio da conversa**: em `[09:31]` Marcos diz que o `customer_id` vem do JWT, e em `[09:32]` Larissa corrige. Sem esse aviso, a IA tende a registrar a primeira versão.

### 2. Geração dos ADRs formais (complemento a cada instância do `/adr-generate`)

Enviado aos 7 agentes paralelos, com variações por ADR. Trecho da versão do ADR de retry:

```text
Generate formal ADR from docs/adrs/potential-adrs/must-document/WEBHOOKS/
politica-retry-backoff-e-dead-letter-com-replay-admin.md
with --language=pt-BR and --context-dir=docs/context

Additional requirements (challenge acceptance criteria):
- The ADR MUST contain sections with these exact pt-BR headings (MADR variant):
  "Status", "Contexto", "Decisão", "Alternativas Consideradas", "Consequências"
  (with "Positivas" and "Negativas" subsections and an explicit trade-off statement).
- Make the attempt-count semantics explicit in "Decisão": 5 intervals counted from
  the first failure (1+5+30+120+720 = 876 min ≈ 14,6 h, matching "quase 15 horas"
  [09:17] Diego) → initial delivery + 5 retries = 6 HTTP calls, then DLQ. State it
  is an interpretation derived from that arithmetic, to be confirmed in RFC review.
- Every claim from the meeting must cite `[hh:mm] Nome`; file paths must be real
  (planned files explicitly marked as planned). Invent nothing; open questions
  (e.g. whether replay reuses the original X-Event-Id) stay open, not answered.
- Do not turn discarded/postponed items into decisions.
```

### 3. Perguntas de revisão que mudaram o resultado

Escritas por mim durante a revisão. São curtas de propósito: apontam um problema e deixam a IA fazer a análise contra a transcrição.

```text
considere um cliente que demore (segure) uma requisicao. Isso atrasaria o worker
```

```text
como ficou a questao do retry?
```

```text
baseado no enunciado do Readme, o que seria mais adequado em relacao as decisoes faltantes?
```

## Iterações e ajustes

Foram **8 iterações principais** até o resultado final. Estas foram as mais relevantes:

**1. O mapeamento inicial ignorou a feature.** O primeiro `/adr-map` rodou sem contexto e produziu um mapa só do código existente: autenticação, pedidos, estoque, e nenhuma menção a webhooks. Os ADRs que sairiam dali documentariam JWT e Prisma, não as decisões da reunião. **Ajuste:** criei `docs/context/` com um symlink para a transcrição e rodei de novo com `--context-dir`. O mapa ganhou um módulo `WEBHOOKS [PLANEJADO]` com as decisões citadas e uma lista do que foi descartado ou adiado. As duas versões estão no histórico (`d68638f` e `4cbc944`).

**2. "5 tentativas" era ambíguo, e a IA não percebeu.** A política de retry tem 5 intervalos (1m/5m/30m/2h/12h), e Diego fala em "quase 15 horas entre primeira falha e última tentativa". Somando: 876 min ≈ 14,6h, o que só fecha com **1 envio inicial + 5 retries = 6 chamadas**. **Ajuste:** registrei a conta no ADR potencial antes da geração (`3d8a7ec`), marcada como interpretação a confirmar. Ela virou a questão Q-08 no RFC.

**3. Formato inconsistente nos ADRs gerados em paralelo.** Os 7 agentes produziram 7 cabeçalhos diferentes: um sem a seção `Status`, datas em 5 formatos, metadados misturando inglês e português, 13 marcadores `[NEEDS INPUT]` e parte dos arquivos numa subpasta `needs-input/`. **Ajuste:** normalização por script (`e2fc632`). Os marcadores viraram subseções "Questões em aberto", e um script confere que todo ADR tem as 7 seções obrigatórias.

**4. "Atende com folga" sem fazer a conta.** O ADR do worker afirmava que o polling de 2s atendia "com folga" o requisito de menos de 10s. Perguntei o que aconteceria com um cliente que segura a requisição. Com um único worker e timeout de 10s, dois eventos de um cliente lento no mesmo lote já estouram os 10s para **todos** os outros clientes: é o mesmo problema que motivou descartar o envio síncrono, deslocado para dentro do worker. A reunião não discutiu isso. **Ajuste:** corrigi a consequência positiva e registrei risco e questão em aberto, sem inventar decisão (`f294b9b`). Virou Q-06 no RFC e o parâmetro `WEBHOOK_CONCURRENCY` no FDD.

**5. Retry quebra a ordem por pedido.** Revisando o retry a meu pedido, a IA percebeu que a ordem por `order_id` do ADR-002 supõe envio na sequência de criação, mas um evento em backoff é ultrapassado pelos eventos seguintes do mesmo pedido (ex.: `PAID` em retry e `SHIPPED` entregue antes). **Ajuste:** consequência negativa e questão em aberto nos ADR-002 e 003, com links entre eles (`319bbe7`). Virou Q-07.

**6. Citação fraca.** Uma consequência do ADR-006 dizia ser "derivada de `[09:40] Marcos`", mas a fala não sustentava a frase. **Ajuste:** reescrita ligando às duas falas reais sobre o portal de desenvolvedor (`cc869e3`).

**7. FDD: "proposta" versus "inventado".** Para deixar o FDD pronto para implementar, a IA propôs preencher o que a reunião não decidiu (nomes de colunas, tamanho do lote, comportamento do replay) com itens marcados `[PROPOSTA]`. Pedi para reavaliar com base no enunciado, e a própria IA concluiu que isso violava a regra de rastreabilidade: uma proposta não tem fonte `TRANSCRICAO` nem `CODIGO`. **Ajuste:** o FDD passou a usar três categorias:
- **Derivado:** reunião + padrões do código. Por exemplo, o formato de erro vem de `error.middleware.ts` e a paginação de `response.ts`.
- **Parametrizado:** o que tem valor indefinido vira variável validada em `env.ts`.
- **Pendente:** decisões reais ficam marcadas `PENDENTE (Q-xx)`, apontando para o RFC.

Arquivos que ainda não existem ganharam a marca **(novo)**.

**8. Contradições entre a reunião e o código, encontradas ao ler o código antes do FDD.**
- Sofia quer a validação de `https` "no schema Zod", Bruno quer o código `WEBHOOK_INVALID_URL`, mas `validate.middleware.ts` converte todo erro Zod em `VALIDATION_ERROR`. **Ajuste:** o código específico vai em `details`, sem alterar middlewares.
- `NotFoundError` fixa o código `NOT_FOUND`. **Ajuste:** os 404 do módulo estendem `AppError` diretamente.
- O `redactPaths` do logger não cobre `secret`. **Ajuste:** registrado como alteração necessária e como risco.

## Como navegar a entrega

**Ordem sugerida de leitura**

1. [`docs/PRD.md`](docs/PRD.md): o problema, o público, o escopo (incluindo o que ficou de fora) e as metas.
2. [`docs/RFC.md`](docs/RFC.md): a proposta de arquitetura, as alternativas descartadas e as **questões em aberto** para revisão.
3. [`docs/adrs/`](docs/adrs/README.md): uma decisão por arquivo, com contexto, alternativas e consequências.
4. [`docs/FDD.md`](docs/FDD.md): como construir. Modelo de dados, fluxos, contratos HTTP, matriz de erros, resiliência, observabilidade e integração com o código existente.
5. [`docs/TRACKER.md`](docs/TRACKER.md): de onde veio cada item. Use-o para verificar qualquer afirmação dos outros documentos.

**Estrutura**

```
.
├── README.md                          este documento (processo)
├── TRANSCRICAO.md                     transcrição da reunião (original, inalterada)
└── docs/
    ├── PRD.md
    ├── RFC.md
    ├── FDD.md
    ├── TRACKER.md                     305 linhas: 85% TRANSCRICAO, 45 CODIGO
    ├── context/
    │   └── TRANSCRICAO.md             symlink para a transcrição (contexto do plugin)
    └── adrs/
        ├── README.md                  índice dos ADRs
        ├── ADR-001-outbox-no-mysql.md
        ├── ADR-002-worker-separado-em-polling.md
        ├── ADR-003-retry-com-backoff-e-dlq.md
        ├── ADR-004-entrega-at-least-once-com-x-event-id.md
        ├── ADR-005-autenticacao-hmac-sha256-por-endpoint.md
        ├── ADR-006-contrato-http-do-webhook.md
        ├── ADR-007-reuso-dos-padroes-do-projeto.md
        └── _processo/                 artefatos intermediários do plugin
            ├── mapping.md             mapa do codebase com o módulo planejado
            ├── potential-adrs-index.md
            └── potential-adrs/        ADRs candidatos, antes da geração formal
```

**Convenções usadas em todos os documentos**

- `[hh:mm] Nome` cita uma fala da transcrição.
- Caminhos como `src/modules/orders/order.service.ts` existem no repositório. Arquivos que a feature vai criar aparecem como **(novo)** ou "(planejado)".
- `PENDENTE (Q-xx)` / `(P-xx)` marca algo que a reunião não decidiu. As questões Q-xx estão no [RFC, seção 5](docs/RFC.md#5-questões-em-aberto), e as pendências de implementação P-xx no [FDD, seção 13](docs/FDD.md#13-pendências-específicas-deste-fdd).
