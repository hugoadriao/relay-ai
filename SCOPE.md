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

| # | Decisão | Status |
|---|---------|--------|
| 1 | Graphify é dependência obrigatória da família de skills de descoberta de projeto. | Fechado |
| 2 | Descoberta do projeto com **duas skills separadas**: `survey` (user-invoked) e `gap-watch` (model-invoked). | Revogado por #15 |
| 3 | Resultado de `survey`/`gap-watch` fica como artefato à parte, consultado sob demanda. | Revisto por #11 |
| 4 | Gatilhos de `survey`: setup inicial do repo e comando manual de atualização do grafo. | Revogado por #15 |
| 5 | Gatilho de `gap-watch`: ao detectar lacuna, agente pede confirmação rápida antes de atualizar. | Revogado por #12 |
| 6 | **Nomes de skills e comandos sempre em inglês**; documentação de apoio em português. | Fechado |
| 7 | Manifesto do plugin segue **Agent Plugins 1.0**; instalação via marketplace. | Revogado por #10 |
| 8 | **Não reimplementar**: skills de engenharia/produtividade vêm do mattpocock/skills; RelayAI cria só o que falta. | Princípio mantido; mecanismo substituído por #10 |
| 9 | `README.md` tem seção **Credits** obrigatória com terceiros usados. | Fechado |
| 10 | **Instalação por projeto via `uvx`**: CLI Python que copia skills para `.agents/skills/` (revisado por #30, #31, #40). | Fechado |
| 11 | Graphify roda com **comportamento padrão**; agentes usam o grafo sempre, via `copilot-instructions.md`. | Fechado |
| 12 | **Atualização do grafo é do Graphify** via hooks git; `gap-watch` removido (revisto por #54). | Fechado |
| 13 | Skills e agentes ficam **fora do grafo** via `.graphifyignore`. | Fechado |
| 14 | Legados da instalação via marketplace removidos. | Fechado |
| 15 | Skill `survey` removida; setup inicial é do `relay-ai init`, refresh manual é `/graphify --update` nativo. | Fechado |
| 16 | Conteúdo próprio em `src/relay_ai/assets/`; renderizado por plataforma (#30). | Revisto por #30 |
| 17 | Primeiro agente: **`langgraph-expert`**, especialista em LangGraph (Python); LangChain como apoio. | Fechado |
| 18 | **`langgraph-expert` consulta doc oficial em tempo real via MCP** (`docs-langchain`, `reference-langchain`). | Fechado |
| 19 | **Roteamento ticket → especialista** sem modificar o Matt: `to-tickets` marca `**Specialist:**`, `/implement` delega. | Fechado |
| 20 | Instrução de roteamento fica em seção própria de `copilot-instructions.md` / `AGENTS.md`, delimitada por marcadores. | Fechado |
| 21 | **Conteúdo do `langgraph-expert`**: Graph API, async de ponta a ponta, state em TypedDict + reducers; TDD + checkpointer. | Fechado |
| 22 | **O que é anti-pattern**: symptomatic fix, dead/redundant code, over-engineering, misuse do LangGraph. | Fechado |
| 23 | **O que o `init` instala não aparece no git** (via `.git/info/exclude`, não `.gitignore`). | Fechado |
| 24 | **Caminhos longos no Windows** detectados antes de instalar; avisa se `len(caminho) + 130 ≥ 260`. | Fechado |
| 25 | **Sem skill de grilling própria**: `grill-me` do mattpocock/skills cobre. | Fechado |
| 26 | mattpocock/skills instalado da **`main`**, sem fixar sha. | Fechado |
| 27 | Debugger via extensão do VS Code (DebugMCP). | Revogado por #31 |
| 28 | **Skill `debugging-python`**: complementa `diagnosing-bugs`; via mcp-debugger (#31); projeções, sem pdb. | Fechado |
| 29 | **Comandos `update` e `uninstall`** com manifesto `.github/relay-ai.json` (revisto por #53). | Fechado |
| 30 | **Plataformas: GitHub Copilot (VS Code) e OpenCode**; skills em `.agents/skills/` (padrão aberto). | Fechado |
| 31 | **Debugger: mcp-debugger** (MIT); version fixada 0.25.1 (revisado por #41, #46). | Fechado |
| 32 | **`AGENTS.md` garantido** se projeto não tem `AGENTS.md` nem `CLAUDE.md`; criado vazio. | Fechado |
| 33 | Depois do `init`/`update`, dev recarrega o editor (VS Code: Reload Window; OpenCode: reiniciar). | Fechado |
| 34 | **Padrões de construção do `langgraph-expert`**: funções por padrão, async de ponta a ponta, state com reducers. | Fechado |
| 35 | **Saída estruturada, artefatos e parâmetros** no `langgraph-expert`: schemas, referências pequenas, dados em storage. | Fechado |
| 36 | **Injeção de serviços no `langgraph-expert`** via contexto de runtime (raiz de composição única). | Fechado |
| 37 | **Organização de prompts**: um Markdown por prompt, carregado uma vez, `PromptTemplate` para variáveis. | Fechado |
| 38 | **Skill `auditing-langgraph`**: auditoria de LangGraph/LangChain para planejar melhorias (revisto por #44). | Revisto por #44 |
| 39 | **Skill `writing-python`**: estilo padrão Python de todos os agentes; ruff 100 colunas + aspas simples. | Fechado |
| 40 | **Graphify por plataforma; grafo gerado pelo dev** (`/graphify .` manual, não pelo `init`). | Fechado |
| 41 | **mcp-debugger: cache aquecido e Node como aviso**, não aborto (revisa #31). | Fechado |
| 42 | **Agente `fastapi-expert`**: especialista na camada de aplicação de projetos FastAPI async. | Fechado |
| 43 | **Padrões de WebSocket e SSE** no `fastapi-expert`. | Fechado |
| 44 | **Skill `auditing-code`**: substitui `auditing-langgraph`; genérica + perfis por framework. | Fechado |
| 45 | **Regras `FAST` do ruff** na `writing-python`. | Fechado |
| 46 | **Skill oficial do mcp-debugger instalada** pelo `init` (da tag do GitHub). | Fechado |
| 47 | **`debugging-python` delega mecânica do debugger** à skill oficial. | Fechado |
| 48 | **Launch ou attach, com receitas** registradas em `docs/agents/debugging.md` (só leitura pelo agente). | Fechado |
| 49 | **Memória de exploração com o Graphify**: `save-result` → `reflect` → `LESSONS.md`. | Fechado |
| 50 | **Como chamar skills no OpenCode**: `@` (não `/`); sem comandos próprios. | Fechado |
| 51 | **ADRs nos especialistas** via `domain-modeling` do Matt; leitura antes de escrever, oferta em três pontos. | Fechado |
| 52 | **Skill `testing-python`**: complementa `tdd`; 100% de linhas e ramos, hermético, AAA. | Fechado |
| 53 | **Versão mínima do Graphify 0.9.94** com oferta de atualização (revisa #29). | Fechado |
| 54 | **Grafo atualizado sob demanda pelos agentes** (`graphify update .` no início da tarefa e após editar). | Fechado |
| 55 | **Blast Radius do PR a partir do grafo**: `graphify affected` + `god-nodes` para risco de mudanças. | Fechado |
| 56 | **Skill `atomic-commits`**: validar e quebrar commits não-atômicos; padrão tipo + verbo infinitivo + descrição (máx 73 chars) + corpo opcional + footer (issue/task); ambas user-invoked (`/@atomic-commits`) e model-invoked; respeita hooks locais. | Fechado |

Veja **[STRUCTURE.md](STRUCTURE.md)** para:
- Layout atual do repositório
- Planejado, pontos a grillar e integração
- Em aberto e fora de escopo
