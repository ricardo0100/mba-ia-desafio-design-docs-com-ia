# Da Reunião ao Documento: Design Docs do Sistema de Webhooks

Pacote de design docs para o **Sistema de Webhooks de Notificação de Pedidos** de um Order Management System (OMS), produzido com IA a partir da transcrição de uma reunião técnica e do código da aplicação.

> O enunciado original do desafio está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia#readme).

---

## Sobre o desafio

Uma empresa que opera um OMS em produção (Node.js, TypeScript, Prisma e MySQL) decidiu, numa reunião de cerca de 55 minutos, criar webhooks que avisam clientes B2B quando o status de um pedido muda. Nada foi documentado além da transcrição literal da call. A tarefa foi transformar essa transcrição e o código existente em documentação acionável: PRD, RFC, FDD, de 5 a 8 ADRs e um tracker que liga cada item à sua origem.

O ponto central do desafio é a **rastreabilidade**. Nenhum requisito, decisão ou restrição pode ser inventado. Também é preciso separar o que a reunião decidiu do que ela descartou ou adiou. A IA foi a ferramenta de produção, e o meu papel foi conduzir o trabalho: definir o que fazer, revisar criticamente, apontar furos e decidir as lacunas que a reunião deixou abertas.

Essas lacunas existem porque o enunciado exige um FDD "acionável o suficiente para um desenvolvedor começar a codar", com endpoints, payloads de exemplo, status codes, matriz de erros, métricas e tracing, e a reunião não detalha boa parte disso. O próprio enunciado admite que decisões técnicas secundárias (formato de payload, timeouts, headers) fiquem no FDD e que ADRs tragam alternativas "plausíveis". Para preencher essas lacunas sem inventar nada, criei a convenção **`[ESCOLHA]`**. Todo item que eu decidi recebe esse marcador e aponta, no tracker, a fala ou o arquivo de código que serviu de base. Assim, nenhuma escolha minha se passa por decisão da reunião, e as que mudam comportamento aparecem no RFC como propostas para o time confirmar (Q6 a Q9).

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
| --- | --- |
| **Claude Code** (extensão do VS Code, modelo Claude Opus 5.5) | Ferramenta principal. Leu o repositório e a transcrição, fez o mapeamento, redigiu todos os documentos e fez os commits por etapa |
| **Scripts de validação gerados pela IA** (bash e Python) | Conferem, a cada documento, se todo `[hh:mm] Nome` citado existe literalmente na transcrição, se todo caminho de arquivo existe, se os links funcionam e se as seções obrigatórias estão presentes. Também calcularam as estatísticas do tracker |
| **Memória do Claude Code** | Guardou preferências de formato entre sessões, por exemplo "sem emojis, usar marcadores `[PALAVRA]`" |

## Workflow adotado

```
1. Mapeamento       código + transcrição → notas/mapeamento.md
2. Ambiguidades     12 lacunas da reunião → decisões do autor, registradas
3. ADRs             7 decisões (6 principais + 1 secundária)
4. Revisão dos ADRs  2 furos encontrados → ADR-002 e ADR-003 ajustados
5. RFC              proposta + alternativas + questões em aberto
6. FDD              fluxos, contratos, erros, integração com o código
7. PRD              consolidação em linguagem de produto
8. Tracker          325 linhas, validado por script
9. README           este documento
10. Validação final checklist do enunciado + revisão manual → ajustes
```

**Ordem.** Segui a ordem sugerida no enunciado: decisões primeiro (ADRs), depois a proposta (RFC), o detalhamento (FDD), a consolidação de produto (PRD) e a rastreabilidade (Tracker). No meio do caminho cheguei a pedir o PRD antes da hora. A IA mostrou onde a ordem estava descrita no enunciado, e retomei a sequência.

**Como organizei a interação com a IA:**
- **Mapear antes de escrever.** Nenhum documento foi gerado antes de existir um mapeamento com timestamp em cada item, separado em decisões, requisitos, descartados, adiados, questões em aberto e ambiguidades ([notas/mapeamento.md](notas/mapeamento.md)).
- **Um documento por etapa e um commit por etapa,** num branch dedicado. Eu revisava, pedia ajustes e só então autorizava o commit. O histórico do git mostra a evolução.
- **Lacunas decididas por mim.** Quando a reunião não decidia algo, a IA apresentava opções com trade-off e uma recomendação. A escolha final era minha e ficava registrada nos documentos com o marcador `[ESCOLHA]`, para nunca parecer decisão da reunião.
- **Log contínuo do processo.** Cada iteração foi anotada em [notas/log-processo.md](notas/log-processo.md) logo depois de acontecer, e esse log é a base desta seção.
- **Validação automática ao fim de cada documento,** antes da minha revisão manual.

## Prompts customizados

**1. Mapeamento dirigido** (início do trabalho). O objetivo era separar o que entra do que não entra, com origem em cada item, e impedir que a IA preenchesse lacunas por conta própria:

```text
Faça o mapeamento do código e da transcrição.
Código: levante caminhos reais de estrutura modular, máquina de estados, transação do
changeStatus, classes/códigos de erro, requireRole, error middleware, logger Pino e
schema Prisma.
Transcrição: extraia em tabelas, sempre com [hh:mm] Nome: decisões fechadas (com
alternativas descartadas), requisitos funcionais, não funcionais/restrições, itens
descartados, adiados e questões em aberto.
Marque ambiguidades em vez de preencher lacunas.
```

**2. Revisão crítica com pergunta direcionada** (revisão dos ADRs). Em vez de pedir "revise os ADRs", fiz uma pergunta específica sobre uma garantia de negócio. Foi essa pergunta que revelou o furo mais importante do pacote:

```text
o ADR 007 garante o limite de 10s?
```

A IA respondeu que não, porque a latência é responsabilidade do ADR-002. Ao revisar o ADR-002 com essa pergunta, ela encontrou um cenário que a primeira versão ignorava: com worker único e timeout de 10s, um cliente lento atrasa os eventos de todos os outros clientes.

**3. Solução restrita pelas decisões já tomadas** (logo depois do furo). Pedi a solução deixando claro que ela não podia quebrar o que a reunião já tinha fechado:

```text
como resolver a questao do cliente lento?
```

A IA comparou 5 opções contra as restrições já fixadas (worker único, polling de 2s, timeout de 10s, ordem por pedido, sem infraestrutura nova). Descartou as que contradiziam a transcrição, como reduzir o timeout ([09:42]) ou usar vários workers ([09:13]). Escolhi o paralelismo por endpoint.

**4. Regra de formato persistente:**

```text
nao use emojis. refatore pra usar uma palavra em caixa alta e entre []
```

A regra foi aplicada retroativamente em todos os arquivos (o emoji de ferramenta virou `[ESCOLHA]` e o de alerta virou `[ATENCAO]`) e salva na memória da ferramenta.

## Iterações e ajustes

Foram **10 iterações principais**, cada uma registrada em commits no histórico do git. As correções mais relevantes:

| # | O que a IA gerou de errado ou superficial | Como foi corrigido |
| --- | --- | --- |
| 1 | **Meta de 10s tratada como garantida.** O ADR-002 dizia que o polling de 2s "atende a meta com folga" | Minha pergunta sobre a meta de 10s expôs o cenário do cliente lento atrasando os demais (5 eventos de um cliente travado somavam cerca de 50s de atraso para os outros). O ADR-002 passou a limitar a meta à "primeira tentativa com o cliente disponível" e ganhou a consequência negativa e a mitigação. O ADR-003 passou a dizer que o retry fica fora da meta |
| 2 | **Mitigação incompleta.** A primeira versão propunha paralelizar "por `order_id`" | Na análise das opções, troquei para paralelo **por `webhook_id`**, que isola os clientes de fato. A mesma análise encontrou outro furo: **o retry quebra a ordem por pedido**, que a reunião dava como garantida. Decidi aceitar e documentar, e isso virou a questão em aberto Q6 do RFC |
| 3 | **"5 tentativas" ambíguo.** A reunião fala em 5 tentativas e lista 5 intervalos | A soma dos intervalos (~14h36) só bate com a janela de "quase 15 horas" se forem 1 envio inicial mais 5 retentativas. Escolhi essa leitura e a apliquei de forma consistente em todos os documentos, com nota de interpretação |
| 4 | **Requisitos que contradiziam o código ou a reunião,** detectados durante a escrita do FDD | (a) `WEBHOOK_INVALID_URL` não chegaria ao cliente, porque o middleware `validate` transforma todo erro de Zod em `VALIDATION_ERROR`. O código passou a ir em `details`. (b) Rejeitar payload acima de 64 KB na inserção bloquearia a mudança de status do pedido, então a rejeição foi para o worker. (c) "A secret antiga vale 24h" não funciona em webhook de saída sem enviar as duas assinaturas, então o `X-Signature` passou a levar dois valores durante a rotação |
| 5 | **Arquivos citados que ainda não existem** (`src/worker.ts`, `src/modules/webhooks/`), o que violaria o critério "nenhum arquivo citado é inexistente" | O script de validação acusou os caminhos. Todos foram marcados como "(novo, a criar)" ou *(novo)* |
| 6 | **Escolhas do autor misturadas com decisões da reunião** | Criei o marcador `[ESCOLHA]` nos documentos e no tracker (30 linhas, 9%). As questões em aberto do RFC foram separadas em "da reunião" (Q1 a Q5) e "surgidas na análise" (Q6 a Q9) |
| 7 | **Inconsistência no repositório base.** `docs-old/adrs/README.md` sugeria nomes no formato `0001-...` | Reescrito como índice no padrão `ADR-NNN-...` exigido pelo enunciado |
| 8 | **Uso de emojis** como marcadores | Substituídos por `[ESCOLHA]`, `[ATENCAO]` e `[NOTA]` em todos os arquivos |
| 9 | **Datas inventadas que contradiziam o próprio PRD.** Os documentos estavam datados de 6 de dezembro, mas o PRD fixava como meta entregar até o fim de novembro, e a transcrição não informa a data | Encontrado na validação final. Os metadados passaram a dizer "Semana da reunião técnica (a transcrição não informa a data)", e os exemplos JSON ganharam uma data neutra |
| 10 | **Decisão do autor apresentada como fato.** O FDD especificava remoção lógica (soft delete) de webhook, mas a reunião só disse "DELETE pra remover" | Na validação final, perguntei se o enunciado permitia as escolhas `[ESCOLHA]`. Classificamos as escolhas por risco. O soft delete virou proposta a validar, como questão Q9 do RFC, e o README ganhou o parágrafo que explica a convenção |

O detalhe de cada iteração está em [notas/log-processo.md](notas/log-processo.md).

## Como navegar a entrega

```
.
├── README.md                     ← este documento (processo)
├── TRANSCRICAO.md                ← fonte: reunião original (não alterada)
├── docs-old/
│   ├── PRD.md                    ← por que e o quê
│   ├── RFC.md                    ← proposta técnica, alternativas e questões em aberto
│   ├── FDD.md                    ← como construir
│   ├── TRACKER.md                ← origem de cada item (325 linhas)
│   └── adrs/
│       ├── README.md             ← índice dos ADRs
│       ├── ADR-001-outbox-no-mysql.md
│       ├── ADR-002-worker-separado-em-polling.md
│       ├── ADR-003-retry-backoff-exponencial-e-dlq.md
│       ├── ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md
│       ├── ADR-005-entrega-at-least-once-com-x-event-id.md
│       ├── ADR-006-reuso-dos-padroes-do-projeto.md
│       └── ADR-007-payload-snapshot-e-filtro-na-insercao.md
└── notas/                        ← material de trabalho (evidência do processo)
    ├── mapeamento.md             ← mapeamento do código e da transcrição, ambiguidades, decisões do autor
    └── log-processo.md           ← registro das 10 iterações
```

**Ordem sugerida de leitura:**

1. **[PRD](docs-old/PRD.md):** o problema, quem são os usuários, o escopo (incluindo o que ficou de fora) e as metas.
2. **[RFC](docs-old/RFC.md):** a solução em visão de arquitetura, as 7 alternativas descartadas e as 9 questões em aberto.
3. **[ADRs](docs-old/adrs/README.md):** o porquê de cada decisão, com alternativas e consequências. Comece pelo ADR-001 (outbox) e pelo ADR-002 (worker).
4. **[FDD](docs-old/FDD.md):** a especificação para implementar: fluxos, contratos HTTP, matriz de erros `WEBHOOK_*`, observabilidade e a seção "Integração com o sistema existente".
5. **[Tracker](docs-old/TRACKER.md):** consulta transversal para saber de onde veio qualquer item.
6. **[notas/](notas/):** opcional. Mostra o mapeamento bruto e a evolução do trabalho.

**Convenções usadas nos documentos:**
- `[hh:mm] Nome` indica uma fala da transcrição.
- `[ESCOLHA]` indica um detalhe que a reunião deixou aberto e o autor decidiu.
- *(novo)* indica um arquivo que ainda será criado na implementação.
