# SCOPE.md

## Projeto

- **Nome**: RelayAI
- **Repositório**: [github.com/hugoadriao/relay-ai](https://github.com/hugoadriao/relay-ai.git)
- **Pacote / comando de instalação**: `relay-ai` (`uvx ... relay-ai init`, ver #10)

## Objetivo do projeto

Funcionar de maneira semelhante ao [mattpocock/skills](https://github.com/mattpocock/skills):
instalação fácil + skills que determinam o escopo de uma atividade e questionam o
desenvolvedor sobre como ela deve ser construída, antes de qualquer código ser escrito.

**Foco**: GitHub Copilot no VS Code e OpenCode (#30). O dev instala o RelayAI **dentro de um projeto
dele**: os `.md` de skills, agentes e comandos são copiados para os caminhos que o VS Code
lê, e todas as dependências (Graphify, skills do mattpocock) ficam instaladas e prontas no
mesmo passo. Suporte a outras ferramentas (Claude Code, Codex, Cursor, etc.) fica para depois.

## Convenções herdadas do mattpocock/skills

- Cada skill é uma pasta com um `SKILL.md` (formato comum, lido por qualquer agente
  compatível).
- **User-invoked**: reachable apenas quando o dev digita o comando. Papel: orquestrar.
- **Model-invoked**: o próprio agente pode decidir usá-la quando a tarefa pede. Papel:
  carregar uma disciplina reutilizável.
- Uma skill user-invoked pode chamar uma model-invoked, nunca o contrário, e uma
  user-invoked nunca chama outra user-invoked diretamente.

## Decisões registradas

Esta tabela é um **índice**: a regra em poucas palavras e o status. O texto completo de cada
decisão (motivo, medições, o que foi testado) está no arquivo linkado em `docs/decisions/`.
Antes de mexer numa área, abra o arquivo das decisões que a tocam (#57).

| # | Decisão (resumo) | Status |
|---|------------------|--------|
| [#1](docs/decisions/01-graphify-required.md) | Graphify é dependência obrigatória do `relay-ai init`, que aborta sem ele. | Fechado |
| #2 | Descoberta por duas skills (`survey` user-invoked, `gap-watch` model-invoked). | Revogado por #15 (`gap-watch` saiu em #12, `survey` em #15) |
| [#3](docs/decisions/03-graph-not-in-grilling.md) | O grafo não alimenta sozinho uma sessão de grilling; fica como artefato consultado sob demanda. | Revisto por #11: agentes consultam o grafo sempre; injetá-lo automaticamente no grilling segue proibido |
| #4 | Gatilhos da `survey` (setup inicial e atualização manual do grafo). | Revogado por #15 |
| #5 | Gatilho do `gap-watch` (lacuna no grafo pede confirmação rápida ao dev). | Revogado por #12 |
| [#6](docs/decisions/06-english-names.md) | Nomes de skills, comandos e identificadores sempre em inglês; documentação de apoio pode ficar em português. | Fechado |
| #7 | Manifesto no padrão Agent Plugins 1.0, instalação via marketplace. | Revogado por #10 |
| [#8](docs/decisions/08-dont-reimplement.md) | Não reimplementar o que já existe: skills de engenharia vêm do mattpocock/skills; o RelayAI só cria o que não existe lá. | Princípio mantido; mecanismo substituído por #10 |
| [#9](docs/decisions/09-readme-credits.md) | O `README.md` tem seção Credits obrigatória (autor, link, uso, licença) para toda dependência externa. | Fechado |
| [#10](docs/decisions/10-uvx-install.md) | Instalação por projeto via `uvx ... relay-ai init` (CLI Python; pré-requisito uv): garante o Graphify, copia skills e agentes, baixa o mattpocock/skills; idempotente. | Fechado; revisto por #30, #31, #40, #41 |
| [#11](docs/decisions/11-graphify-default.md) | O Graphify roda com o comportamento padrão; os agentes o usam sempre para descoberta, pelo `copilot-instructions.md` que ele gera. | Fechado |
| [#12](docs/decisions/12-graphify-hooks.md) | Atualização do grafo é do Graphify (`graphify hook install` no `init`, em repositório git); `gap-watch` removido. | Fechado; revisto por #40 e #54 |
| [#13](docs/decisions/13-graphifyignore.md) | Skills e agentes instalados entram no `.graphifyignore`, para não poluir o grafo com conteúdo que não é do dev. | Fechado; pastas por #30 |
| [#14](docs/decisions/14-legacy-removed.md) | Legados do marketplace removidos (`plugin.json`, `marketplace.json`, `com.github.copilot/`). | Fechado |
| [#15](docs/decisions/15-survey-removed.md) | Skill `survey` removida: `init`, hooks e `/graphify --update` já cobrem o papel. | Fechado |
| [#16](docs/decisions/16-assets-in-package.md) | Conteúdo próprio dentro do pacote, em `src/relay_ai/assets/`. | Revisto por #30: skills em `.agents/skills/`, agentes com fonte única |
| [#17](docs/decisions/17-langgraph-expert.md) | Agente `langgraph-expert`, especialista só em LangGraph (Python), na fase de implementação. | Fechado; escopo estendido por #34 |
| [#18](docs/decisions/18-langchain-docs-mcp.md) | O `langgraph-expert` consulta a doc oficial em tempo real via MCP (`docs-langchain`, `reference-langchain`), configurados pelo `init`. | Fechado |
| [#19](docs/decisions/19-specialist-routing.md) | Roteamento ticket → especialista por instrução: `**Specialist:**` no corpo do ticket, `/implement` delega como subagente. Sem modificar o Matt. | Fechado |
| [#20](docs/decisions/20-routing-section.md) | A instrução de #19 vive numa seção `relay-ai` delimitada por marcadores no `copilot-instructions.md`, gerada do frontmatter dos agentes. | Fechado; no OpenCode vai para o `AGENTS.md` (#30) |
| [#21](docs/decisions/21-langgraph-content.md) | Conteúdo do `langgraph-expert`: Graph API, async de ponta a ponta, TypedDict + reducers, TDD, checkpointer + `interrupt()`, doc via MCP, postura enfática. | Fechado; ampliado por #34 |
| [#22](docs/decisions/22-anti-patterns.md) | O agente julga o código pelo propósito (symptomatic fix, dead/redundant code, over-engineering, LangGraph misuse), a serviço da simplicidade, e padroniza. | Fechado; ampliado por #34 e #56 |
| [#23](docs/decisions/23-hide-from-git.md) | O que o `init` instala fica no bloco `relay-ai` do `.git/info/exclude`; arquivos do Graphify seguem visíveis; arquivos já versionados são alterados com aviso. | Fechado; exceção de #49 |
| [#24](docs/decisions/24-windows-long-paths.md) | Windows: o `init` aborta antes de instalar se `len(projeto) + 130 ≥ 260` com caminhos longos desligados. | Fechado |
| [#25](docs/decisions/25-no-grilling-skill.md) | Sem skill de grilling própria; o `grill-me`/`grilling` do Matt cobre. | Fechado |
| [#26](docs/decisions/26-matt-from-main.md) | O mattpocock/skills é instalado da `main`, sem fixar sha. | Fechado |
| #27 | Debugger via extensão do VS Code (DebugMCP). | Revogado por #31; código removido |
| [#28](docs/decisions/28-debugging-python.md) | Skill `debugging-python`: complementa o `diagnosing-bugs`; observar, não inferir; economia de tokens; corrigir a causa; model-invoked (nome provisório). | Fechado; revisto por #31, #46–#48 |
| [#29](docs/decisions/29-update-uninstall.md) | Comandos `update` e `uninstall`; manifesto `.github/relay-ai.json`; só substitui o que o RelayAI instalou; preserva LF/CRLF. | Fechado; revisto por #53 |
| [#30](docs/decisions/30-platforms.md) | Plataformas Copilot e OpenCode: skills em `.agents/skills/`, `AGENTS.md`, agentes de fonte única renderizados por plataforma, MCP neutro, `--platform`. | Fechado; Graphify no OpenCode por #40 |
| [#31](docs/decisions/31-mcp-debugger.md) | Debugger: mcp-debugger 0.25.1 (stdio, versão fixada, sem IDE); `debugpy` fora das dependências do projeto. | Fechado; revisto por #41 e #46 |
| [#32](docs/decisions/32-agents-md.md) | Sem `AGENTS.md` nem `CLAUDE.md`, o `init` cria um `AGENTS.md` vazio para o setup do Matt. | Fechado |
| [#33](docs/decisions/33-reload-editor.md) | Depois do `init`/`update`, orientar o dev a recarregar o editor. | Fechado |
| [#34](docs/decisions/34-langgraph-build-patterns.md) | Padrões de construção do `langgraph-expert`: funções por padrão, configuração é dado, dependências pelo runtime, async, state com reducers explícitos, desempate com #22. | Fechado; decisões estruturais podem virar ADR (#51) |
| [#35](docs/decisions/35-structured-output-artifacts.md) | Saída estruturada sempre que o código consome a resposta; artefatos como referência pequena, nunca dados brutos; parâmetros vs runtime. | Fechado |
| [#36](docs/decisions/36-service-injection.md) | Serviços injetados pelo `context_schema`, raiz de composição única no lifespan do FastAPI; serviços nunca no state. | Fechado |
| [#37](docs/decisions/37-prompt-organization.md) | Prompts: um arquivo Markdown cada, carregado uma vez, um único mecanismo de variáveis; analisa o padrão do projeto antes. | Fechado |
| [#38](docs/decisions/38-auditing-langgraph.md) | Skill `auditing-langgraph`: auditoria de LangGraph/LangChain para planejar melhorias com `/to-spec` e `/to-tickets`. | Revisto por #44 (virou perfil); corrigido por #50 |
| [#39](docs/decisions/39-writing-python.md) | Skill `writing-python`: estilo padrão de código Python (ruff 100 colunas, aspas simples, imports, ordenação, type hints, PEP 695, código em inglês); a configuração do projeto vence. | Fechado; regras `FAST` por #45 |
| [#40](docs/decisions/40-graphify-per-platform.md) | Graphify instalado conforme a plataforma; o `init` não constrói o grafo, o dev roda `/graphify .`; hooks mantidos. | Fechado; revisto por #53 |
| [#41](docs/decisions/41-mcp-debugger-cache.md) | Cache do mcp-debugger aquecido no `init`, comando com `--prefer-offline`; Node ausente vira aviso, não aborto. | Fechado |
| [#42](docs/decisions/42-fastapi-expert.md) | Agente `fastapi-expert` para a camada de aplicação FastAPI, com a skill oficial lida da versão instalada; async por padrão; fronteira com o `langgraph-expert`. | Fechado |
| [#43](docs/decisions/43-websocket-sse.md) | Padrões de WebSocket e SSE do `fastapi-expert`: handshake, protocolo tipado, `TaskGroup`, fechamento único. | Fechado |
| [#44](docs/decisions/44-auditing-code.md) | Skill `auditing-code`: procedimento genérico + perfis por framework (`langgraph`, `fastapi`); um relatório por perfil em `docs/audits/`. | Fechado; ajustada por #49, #51, #54 |
| [#45](docs/decisions/45-ruff-fast-rules.md) | Regras `FAST001`–`FAST003` do ruff entram no bloco proposto pela `writing-python`. | Fechado |
| [#46](docs/decisions/46-mcp-debugger-skill.md) | O `init` instala a skill oficial do mcp-debugger, baixada da tag do GitHub da versão configurada. | Fechado |
| [#47](docs/decisions/47-debugging-delegates.md) | A `debugging-python` delega a mecânica do debugger à skill oficial; o debugger é para estado que só existe em execução. | Fechado |
| [#48](docs/decisions/48-launch-attach.md) | Launch ou attach: o agente sempre pergunta o modo; receitas gravadas por projeto em `docs/agents/debugging.md`. | Fechado |
| [#49](docs/decisions/49-exploration-memory.md) | Memória de exploração pelo ciclo do Graphify (`save-result` → `reflect` → `LESSONS.md`), por instrução na seção `relay-ai`. | Fechado; ajustada por #54 |
| [#50](docs/decisions/50-opencode-skills.md) | Como chamar skills no OpenCode (`@` no 2.x, `/skills`); sem comandos próprios; mensagens finais por plataforma. | Fechado |
| [#51](docs/decisions/51-adrs.md) | ADRs nos especialistas pela `domain-modeling` do Matt: leem antes, oferecem depois, em inglês, só com o sim do dev. | Fechado |
| [#52](docs/decisions/52-testing-python.md) | Skill `testing-python`: complementa o `tdd`; cobertura de linhas e ramos; testes herméticos; evita accidental cost. | Fechado |
| [#53](docs/decisions/53-graphify-min-version.md) | Versão mínima do Graphify (0.9.94) verificada no `init`/`update`, com oferta de atualização. | Fechado |
| [#54](docs/decisions/54-graph-freshness.md) | Os agentes rodam `graphify update .` sob demanda (início da tarefa com código alterado; depois de editar código). | Fechado |
| [#55](docs/decisions/55-pr-blast-radius.md) | Blast Radius do PR a partir de `graphify affected --relation calls` e `god-nodes`, por instrução. | Fechado |
| [#56](docs/decisions/56-necessity-check.md) | Análise de necessidade no `langgraph-expert`: o quê, por quê, quem já cobre, veredito. | Fechado |
| [#57](docs/decisions/57-scope-split.md) | O `SCOPE.md` é um índice com uma linha por decisão; o texto completo de cada uma fica em `docs/decisions/NN-slug.md`, lido sob demanda. | Fechado |
| [#58](docs/decisions/58-repo-graph-versioning.md) | No repositório do RelayAI, `example/` fica fora do git e do grafo, e do `graphify-out/` só o grafo, o relatório e a memória são versionados. | Fechado |

## Layout atual do repositório

```
relay-ai/
├── pyproject.toml           # pacote Python da CLI (hatchling) — ver #10
├── src/relay_ai/            # CLI `relay-ai init`
│   └── assets/              # conteúdo próprio (#16)
│       ├── agents/langgraph-expert.md   # fonte única, renderizada por plataforma (#30)
│       ├── agents/fastapi-expert.md     # #42, #43
│       ├── skills/auditing-code/        # #44 (SKILL.md + modelo do relatório + perfis)
│       ├── skills/writing-python/       # #39 (estilo padrão de código Python)
│       ├── skills/testing-python/       # #52 (testes Python; SKILL.md + referências)
│       ├── skills/debugging-python/     # #28, #47, #48 (SKILL.md + referências)
│       └── mcp.json                     # servidores MCP, formato neutro (#18, #31)
├── docs/agents/             # configuração das skills do mattpocock/skills para desenvolver o RelayAI
├── docs/decisions/          # texto completo de cada decisão do índice acima: NN-slug.md (#57)
├── .scratch/<feature>/      # issues locais: spec.md + issues/NN-<slug>.md (docs/agents/issue-tracker.md)
├── README.md
├── SCOPE.md
└── CLAUDE.md                # carregado automaticamente pelo Claude Code; importa este arquivo
```

O que o `init` gera no projeto do dev:

```
<projeto>/
├── .agents/skills/<skill>/SKILL.md  # RelayAI + mattpocock/skills, todas as plataformas (#30)
├── AGENTS.md                        # criado se não houver (#32); seção relay-ai no OpenCode
├── .github/
│   ├── agents/<agente>.agent.md     # Copilot (#30)
│   ├── copilot-instructions.md      # Copilot: seção do Graphify + seção relay-ai (#20, #39, #49, #52, #54, #55)
│   └── relay-ai.json                # manifesto (#29)
├── .vscode/mcp.json                 # Copilot: servidores MCP (#18, #31)
├── .opencode/agents/<agente>.md     # OpenCode (#30)
├── opencode.json                    # OpenCode: servidores MCP (#30, #31)
├── .graphifyignore                  # pastas de agentes e skills (#13) e docs/audits/ (#38)
├── docs/audits/                     # relatórios da auditing-code, um por framework (#44)
├── docs/agents/debugging.md         # receitas de debug gravadas pelo agente, não pelo init (#48)
└── graphify-out/                    # grafo gerado pelo dev com `/graphify .` (#40); memória em memory/ (#49)
```

**Nota:** `CLAUDE.md` existe para orientar o *desenvolvimento* deste projeto no Claude
Code — não é um artefato que o RelayAI entrega para quem instala no Copilot. Não confundir
com a decisão de "fora de escopo: suporte a agentes além do GitHub Copilot", que é sobre o
produto final, não sobre a ferramenta usada para construí-lo.

## Planejado (anunciado, ainda não grillado)

- **`fastapi-expert`** (#42, #43) — escrito; falta validar num projeto real.
- **`langgraph-expert`** (#17–#21) — escrito; falta validar no VS Code (abaixo).
- **`debugging-python`** (#27, #28) — escrita; falta validar num projeto real.
- **`auditing-code`** (#44) — o perfil `langgraph` foi validado pelo dev (como `auditing-langgraph`); falta validar a escolha de perfis e o perfil `fastapi`.
- **`writing-python`** (#39) — escrita; falta validar num projeto real.
- **Memória de exploração** (#49) — escrita; falta validar num projeto real e medir o ganho.
- **ADRs nos especialistas** (#51) — escritos; falta validar num projeto real.
- **`testing-python`** (#52) — escrita; falta validar num projeto real.
- **Grafo atualizado sob demanda** (#54) — escrito; falta validar num projeto real.
- **Blast Radius do PR pelo grafo** (#55) — escrito; falta validar num projeto real.
- **Análise de necessidade no `langgraph-expert`** (#56) — escrita; falta validar num projeto real.

Pontos a grillar antes de escrever:

- Validar no VS Code o `langgraph-expert`: (a) o `/to-tickets` marca `**Specialist:**` e
  o `/implement`/`/implement-spec` delegam ao especialista (#19); (b) os handoffs
  funcionam, inclusive `/grill-me` como `prompt`; (c) os servidores MCP sobem e o agente
  os consulta; (d) ferramentas e skills (`tdd`, `diagnosing-bugs`) disponíveis nele. No
  primeiro teste (Copilot em ambiente de cliente) só o uso do grafo pôde ser validado: os
  MCP foram bloqueados e o agente caiu para a doc oficial direto. Repetir no OpenCode.
- Validar a `debugging-python` num projeto real: (a) a skill é carregada sozinha ao depurar
  (model-invoked), junto com a skill oficial `mcp-debugger`; (b) o agente pergunta launch ou
  attach a cada sessão; (c) na primeira vez de cada modo, descobre compose, Dockerfile e uv,
  funciona de ponta a ponta e grava a receita em `docs/agents/debugging.md` (e o override);
  (d) numa segunda sessão, reaproveita a receita e só revalida o que mudou; (e) a limpeza
  volta ao estado encontrado; (f) o agente prefere projeções a despejar valores. Depois do
  teste, confirmar nome e invocação (#28).
- Validar a `auditing-code` num projeto real: (a) `/auditing-code` sem perfil detecta os
  frameworks pelas dependências e gera um relatório por perfil; (b) cada perfil é auditado
  pelo seu especialista como subagente; (c) achados da fronteira vão para um relatório só;
  (d) a reauditoria de LangGraph reaproveita os slugs dos relatórios da
  `auditing-langgraph`; (e) a auditoria e os especialistas que ela chama gravam memória das
  consultas ao grafo (#49) sem tocar no código; (f) um desvio aceito por um ADR aparece em
  Conforming ("accepted by ADR-NNNN") e não como achado, e depois do grilling de um achado
  `structural` a skill oferece o ADR (#51).
- Validar o `fastapi-expert` num projeto real: (a) o agente localiza e lê a skill oficial
  do FastAPI instalado (e avisa abaixo da 0.134); (b) o `/to-tickets` separa os tickets do
  grafo e da aplicação e o de integração vai para o `fastapi-expert`; (c) os padrões de
  WebSocket aparecem ao implementar e revisar um handler; (d) a política de mensagens
  seguidas é perguntada ao dev, não escolhida.
- Validar a `writing-python` num projeto real: (a) a skill é carregada ao escrever Python, por
  qualquer agente; (b) o agente roda `ruff check --fix` e `ruff format` depois de escrever;
  (c) num projeto com configuração própria de ruff, ela vence; (d) num projeto sem
  configuração, o agente propõe o bloco em vez de aplicá-lo.
- Validar a memória de exploração (#49) num projeto real, no Copilot e no OpenCode: (a) o
  agente roda `graphify reflect --if-stale` e lê o `LESSONS.md` antes de explorar; (b) grava
  com `graphify save-result` só depois de conferir no código, com o resultado certo
  (`corrected` com o local quando o grafo errou); (c) repassa a regra ao subagente; (d) dá a
  linha final com as memórias gravadas; (e) antes de citar um método ou um nome comum, roda o
  `graphify explain` e, se for ambíguo, cita o id. **Medição do ganho**: a mesma pergunta de exploração em
  duas sessões novas, sem memória e depois com memória (já com duas respostas úteis para o nó
  virar fonte preferida), contando consultas ao grafo, buscas e leituras de arquivo.
- Validar os ADRs nos especialistas (#51) num projeto real: (a) antes de propor uma mudança
  estrutural, o especialista lê os ADRs da área e não repropõe o que foi decidido (e, quando
  vale reabrir, usa o formato do Matt); (b) oferece o ADR nos três pontos (mudança estrutural
  aceita, convenção única, política de produto) só quando o critério do Matt vale, e grava em
  inglês pela `domain-modeling` só com o sim do dev; (c) como subagente, relata a candidata e
  o agente principal a oferece; (d) sem ADRs no projeto, não comenta a ausência.
- Validar a `testing-python` (#52) num projeto real: (a) a skill é carregada sozinha ao
  escrever ou atualizar testes, por qualquer agente, junto com o `tdd`; (b) o agente escolhe
  o nível de ferramenta pelo que o projeto declara e não sugere instalar nada; (c) roda a
  suíte completa antes e depois e mede o coverage da mudança (linhas e ramos); (d) a suíte
  passa com o `.env` vazio e o agente não lê o `.env`; (e) um teste com accidental cost é
  evitado ou aparece no `--durations` com a justificativa; (f) testes fora das regras são
  apontados e só mudam com aprovação.
- Validar o grafo atualizado sob demanda (#54) num projeto real, no Copilot e no OpenCode:
  (a) o agente roda `graphify update .` no início da tarefa quando o `git status` mostra código
  alterado (e não roda com a árvore limpa), sempre fora do git, e uma vez depois de editar
  código, antes da próxima consulta ao grafo; (b) a ordem `update` → `reflect --if-stale` →
  `LESSONS.md`; (c) repassa a regra ao subagente que explora código; (d) numa falha ou recusa,
  não usa `--force`, avisa o dev com o comando e segue com busca textual (a recusa não foi
  reproduzível com código: observar quando acontecer, ou simular uma falha do comando); (e) a
  `auditing-code` atualiza o grafo antes da primeira consulta.
- Validar o Blast Radius do PR pelo grafo (#55) num projeto real, no Copilot e no OpenCode:
  (a) ao escrever um PR com grafo e funções ou classes alteradas, o agente roda o `affected` com
  `--relation calls` para cada uma e o `god-nodes`; (b) resolve um rótulo ambíguo pelo id; (c) o
  Blast Radius mantém a palavra da skill `pr`, continua com os riscos que o agente já apontaria e
  acrescenta só chamadores fora do diff, com `arquivo:linha` e a consequência; (d) sem grafo ou
  num PR sem funções nem classes alteradas, sai como a `pr` o escreve.
- Validar a análise de necessidade (#56) num projeto real: (a) diante de código que lê o
  state ou as mensagens programaticamente, o `langgraph-expert` responde o quê, por quê, quem
  já cobre e o veredito antes de mudar; (b) aponta a causa anterior quando a necessidade foi
  criada por ela (ex.: subagente sem o histórico) e remove junto o que só existia para o
  código; (c) mantém o código determinístico de segurança, conferência e regras de negócio;
  (d) aplica a análise antes de escrever código novo; (e) no `multi_agent_system`, chega aos
  vereditos do `memory_agent`, do `_TaskAsUserMessage` e do `_compress_memory`.
- Validar no OpenCode: o agente como subagente e via `@langgraph-expert`, as skills em
  `.agents/skills/`, o `opencode.json` aceito e a integração do Graphify.
- Nomes (em inglês, #6), escopo de cada agente e quais `tools`/`handoffs` o frontmatter
  declara.
- Se os agentes usam explicitamente o grafo do Graphify ou se basta o
  `copilot-instructions.md` (#11).

## Em aberto (próximos pontos a grillar)

- Publicar no PyPI (para `uvx relay-ai init`) e quando.
- Adicionar um arquivo `LICENSE` ao repositório (o pacote declara MIT, mas o arquivo não
  existe).

## Fora de escopo (por enquanto)

- Suporte a ferramentas além do GitHub Copilot e do OpenCode (#30).
- Qualquer coisa que dependa do Graphify Cloud (o projeto usa só o Graphify local/CLI).
