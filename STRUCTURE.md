# STRUCTURE.md

## Layout atual do repositório

```
relay-ai/
├── pyproject.toml           # pacote Python da CLI (hatchling) — ver decisão #10
├── src/relay_ai/            # CLI `relay-ai init`
│   └── assets/              # conteúdo próprio (decisão #16)
│       ├── agents/langgraph-expert.md   # fonte única, renderizada por plataforma (#30)
│       ├── agents/fastapi-expert.md     # #42, #43
│       ├── skills/auditing-code/        # #44 (SKILL.md + modelo do relatório + perfis)
│       ├── skills/writing-python/       # #39 (estilo padrão de código Python)
│       ├── skills/testing-python/       # #52 (testes Python; SKILL.md + referências)
│       ├── skills/debugging-python/     # #28, #47, #48 (SKILL.md + referências)
│       └── mcp.json                     # servidores MCP, formato neutro (#18, #31)
├── docs/agents/             # configuração das skills do mattpocock/skills para desenvolver o RelayAI
├── .scratch/<feature>/      # issues locais: spec.md + issues/NN-<slug>.md (docs/agents/issue-tracker.md)
├── README.md
├── SCOPE.md
├── STRUCTURE.md             # (este arquivo)
└── CLAUDE.md                # carregado automaticamente pelo Claude Code; importa SCOPE.md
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

**Nota:** `CLAUDE.md` existe para orientar o *desenvolvimento* deste projeto no Claude Code — não é um artefato que o RelayAI entrega para quem instala no Copilot.

---

## Planejado (anunciado, ainda não grillado)

- **`fastapi-expert`** (#42, #43) — escrito; falta validar num projeto real.
- **`langgraph-expert`** (#17–#21) — escrito; falta validar no VS Code.
- **`debugging-python`** (#27, #28) — escrita; falta validar num projeto real.
- **`auditing-code`** (#44) — o perfil `langgraph` foi validado pelo dev; falta validar a escolha de perfis e o perfil `fastapi`.
- **`writing-python`** (#39) — escrita; falta validar num projeto real.
- **Memória de exploração** (#49) — escrita; falta validar num projeto real e medir o ganho.
- **ADRs nos especialistas** (#51) — escritos; falta validar num projeto real.
- **`testing-python`** (#52) — escrita; falta validar num projeto real.
- **Grafo atualizado sob demanda** (#54) — escrito; falta validar num projeto real.
- **Blast Radius do PR pelo grafo** (#55) — escrito; falta validar num projeto real.

### Pontos a grillar antes de escrever conteúdo novo

- Validar no VS Code o `langgraph-expert`: (a) o `/to-tickets` marca `**Specialist:**` e o `/implement`/`/implement-spec` delegam ao especialista (#19); (b) os handoffs funcionam, inclusive `/grill-me` como `prompt`; (c) os servidores MCP sobem e o agente os consulta; (d) ferramentas e skills (`tdd`, `diagnosing-bugs`) disponíveis nele.

- Validar a `debugging-python` num projeto real: (a) a skill é carregada sozinha ao depurar (model-invoked), junto com a skill oficial `mcp-debugger`; (b) o agente pergunta launch ou attach a cada sessão; (c) na primeira vez de cada modo, descobre compose, Dockerfile e uv, funciona de ponta a ponta e grava a receita em `docs/agents/debugging.md`; (d) numa segunda sessão, reaproveita a receita e só revalida o que mudou; (e) a limpeza volta ao estado encontrado; (f) o agente prefere projeções a despejar valores. Depois do teste, confirmar nome e invocação (#28).

- Validar a `auditing-code` num projeto real: (a) `/auditing-code` sem perfil detecta os frameworks pelas dependências e gera um relatório por perfil; (b) cada perfil é auditado pelo seu especialista como subagente; (c) achados da fronteira vão para um relatório só; (d) a reauditoria de LangGraph reaproveita os slugs dos relatórios da `auditing-langgraph`; (e) a auditoria e os especialistas que ela chama gravam memória das consultas ao grafo (#49) sem tocar no código; (f) um desvio aceito por um ADR aparece em Conforming ("accepted by ADR-NNNN") e não como achado, e depois do grilling de um achado `structural` a skill oferece o ADR (#51).

- Validar o `fastapi-expert` num projeto real: (a) o agente localiza e lê a skill oficial do FastAPI instalado (e avisa abaixo da 0.134); (b) o `/to-tickets` separa os tickets do grafo e da aplicação e o de integração vai para o `fastapi-expert`; (c) os padrões de WebSocket aparecem ao implementar e revisar um handler; (d) a política de mensagens seguidas é perguntada ao dev, não escolhida.

- Validar a `writing-python` num projeto real: (a) a skill é carregada ao escrever Python, por qualquer agente; (b) o agente roda `ruff check --fix` e `ruff format` depois de escrever; (c) num projeto com configuração própria de ruff, ela vence; (d) num projeto sem configuração, o agente propõe o bloco em vez de aplicá-lo.

- Validar a memória de exploração (#49) num projeto real, no Copilot e no OpenCode: (a) o agente roda `graphify reflect --if-stale` e lê o `LESSONS.md` antes de explorar; (b) grava com `graphify save-result` só depois de conferir no código; (c) repassa a regra ao subagente; (d) dá a linha final com as memórias gravadas; (e) antes de citar um método ou um nome comum, roda o `graphify explain` e, se for ambíguo, cita o id.

- Validar os ADRs nos especialistas (#51) num projeto real: (a) antes de propor uma mudança estrutural, o especialista lê os ADRs da área e não repropõe o que foi decidido; (b) oferece o ADR nos três pontos (mudança estrutural aceita, convenção única, política de produto) só quando o critério do Matt vale; (c) como subagente, relata a candidata e o agente principal a oferece; (d) sem ADRs no projeto, não comenta a ausência.

- Validar a `testing-python` (#52) num projeto real: (a) a skill é carregada sozinha ao escrever ou atualizar testes, por qualquer agente, junto com o `tdd`; (b) o agente escolhe o nível de ferramenta pelo que o projeto declara e não sugere instalar nada; (c) roda a suíte completa antes e depois e mede o coverage da mudança (linhas e ramos); (d) a suíte passa com o `.env` vazio e o agente não lê o `.env`; (e) um teste com accidental cost é evitado ou aparece no `--durations` com a justificativa; (f) testes fora das regras são apontados e só mudam com aprovação.

- Validar o grafo atualizado sob demanda (#54) num projeto real, no Copilot e no OpenCode: (a) o agente roda `graphify update .` no início da tarefa quando o `git status` mostra código alterado; (b) a ordem `update` → `reflect --if-stale` → `LESSONS.md`; (c) repassa a regra ao subagente que explora código; (d) numa falha ou recusa, não usa `--force`, avisa o dev e segue com busca textual; (e) a `auditing-code` atualiza o grafo antes da primeira consulta.

- Validar o Blast Radius do PR pelo grafo (#55) num projeto real, no Copilot e no OpenCode: (a) ao escrever um PR com grafo e funções ou classes alteradas, o agente roda o `affected` com `--relation calls` para cada uma; (b) resolve um rótulo ambíguo pelo id; (c) o Blast Radius mantém a palavra da skill `pr`, continua com os riscos que o agente já apontaria e acrescenta só chamadores fora do diff; (d) sem grafo ou num PR sem funções nem classes alteradas, sai como a `pr` o escreve.

- Validar no OpenCode: o agente como subagente e via `@langgraph-expert`, as skills em `.agents/skills/`, o `opencode.json` aceito e a integração do Graphify.

- Nomes (em inglês, #6), escopo de cada agente e quais `tools`/`handoffs` o frontmatter declara.

---

## Em aberto (próximos pontos a grillar)

- Publicar no PyPI (para `uvx relay-ai init`) e quando.
- Adicionar um arquivo `LICENSE` ao repositório (o pacote declara MIT, mas o arquivo não existe).

---

## Fora de escopo (por enquanto)

- Suporte a ferramentas além do GitHub Copilot e do OpenCode (#30).
- Qualquer coisa que dependa do Graphify Cloud (o projeto usa só o Graphify local/CLI).
