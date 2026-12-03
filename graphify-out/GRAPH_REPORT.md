# Graph Report - relay-ai  (2026-12-03)

## Corpus Check
- 98 files · ~49,632 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 2 file(s) not represented in the graph (top: (none) 2)

## Summary
- 618 nodes · 969 edges · 210 communities (18 shown, 192 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 42 edges (avg confidence: 0.95)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `fad9a457`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- install.py
- graphify.py
- Launch and attach
- cli.py
- mcp.py
- content.py
- instructions.py
- SCOPE.md
- SCOPE.md
- Testing Python
- 03-graph-not-in-grilling.md
- RelayAI
- 06-english-names.md
- Python code style
- 08-dont-reimplement.md
- 09-readme-credits.md
- How you build
- 10-uvx-install.md
- 11-graphify-default.md
- 12-graphify-hooks.md
- 13-graphifyignore.md
- 14-legacy-removed.md
- 16-assets-in-package.md
- 17-langgraph-expert.md
- 18-langchain-docs-mcp.md
- 20-routing-section.md
- 21-langgraph-content.md
- 24-windows-long-paths.md
- RelayAI
- 25-no-grilling-skill.md
- 26-matt-from-main.md
- How you build
- 29-update-uninstall.md
- Auditing code
- 30-platforms.md
- 31-mcp-debugger.md
- 32-agents-md.md
- Domain Docs
- 33-reload-editor.md
- 34-langgraph-build-patterns.md
- 35-structured-output-artifacts.md
- 36-service-injection.md
- Issue tracker: Local Markdown
- 37-prompt-organization.md
- 38-auditing-langgraph.md
- 39-writing-python.md
- 40-graphify-per-platform.md
- 41-mcp-debugger-cache.md
- 42-fastapi-expert.md
- 43-websocket-sse.md
- 44-auditing-code.md
- 45-ruff-fast-rules.md
- 46-mcp-debugger-skill.md
- 47-debugging-delegates.md
- 48-launch-attach.md
- 50-opencode-skills.md
- 51-adrs.md
- triage-labels.md
- 52-testing-python.md
- 53-graphify-min-version.md
- 54-graph-freshness.md
- 56-necessity-check.md
- 57-scope-split.md
- relay-ai

## God Nodes (most connected - your core abstractions)
1. `install()` - 37 edges
2. `SetupError` - 31 edges
3. `Platform` - 29 edges
4. `uninstall()` - 21 edges
5. `info()` - 18 edges
6. `capture()` - 15 edges
7. `installed_manifest()` - 14 edges
8. `_run()` - 14 edges
9. `is_git_repository()` - 14 edges
10. `check_graphify_version()` - 14 edges

## Surprising Connections (you probably didn't know these)
- `Decisão #49 — exploration-memory` --references--> `main()`  [INFERRED]
  docs/decisions/49-exploration-memory.md → src/relay_ai/cli.py
- `Decisão #55 — pr-blast-radius` --references--> `install()`  [INFERRED]
  docs/decisions/55-pr-blast-radius.md → src/relay_ai/install.py
- `Decisão #55 — pr-blast-radius` --references--> `uninstall()`  [INFERRED]
  docs/decisions/55-pr-blast-radius.md → src/relay_ai/uninstall.py
- `Exploration memory` --references--> `main()`  [INFERRED]
  README.md → src/relay_ai/cli.py
- `Decisão #55 — pr-blast-radius` --references--> `_ask_platforms()`  [INFERRED]
  docs/decisions/55-pr-blast-radius.md → src/relay_ai/cli.py

## Import Cycles
- None detected.

## Communities (210 total, 192 thin omitted)

### Community 0 - "install.py"
Cohesion: 0.17
Nodes (28): remove_if_empty(), remove_installed(), is_git_repository(), configure_project(), remove_from_graphify_ignore(), uninstall_from_project(), install(), installed_manifest() (+20 more)

### Community 4 - "graphify.py"
Cohesion: 0.17
Nodes (27): warn(), SetupError, _exclude_file(), exclude_from_git(), excluded_paths(), _git(), modified_tracked_files(), _pattern() (+19 more)

### Community 5 - "Launch and attach"
Cohesion: 0.05
Nodes (36): Common causes, Debugging asyncio, The program hangs, Turn on asyncio debug mode, Catalog template, Using the debugger sparingly, Common causes, Debugging the environment (+28 more)

### Community 6 - "cli.py"
Cohesion: 0.15
Nodes (18): Decisão #49 — exploration-memory, Decisão #55 — pr-blast-radius, Exploration memory, _ask_platforms(), _init_platforms(), main(), _next_steps(), _report_update() (+10 more)

### Community 7 - "mcp.py"
Cohesion: 0.25
Nodes (14): asset(), load_json(), save_json(), warn_not_plain_json(), add_mcp_servers(), install_server_skills(), legacy_server_key(), managed_server_keys() (+6 more)

### Community 11 - "content.py"
Cohesion: 0.19
Nodes (13): Agent, _can_replace(), _download(), _downloaded_repository(), install_archive_skill(), install_mattpocock_skills(), install_relay_agents(), install_relay_skills() (+5 more)

### Community 12 - "instructions.py"
Cohesion: 0.37
Nodes (7): read_block(), remove_block(), upsert_block(), _add_to_graphify_ignore(), line_ending(), read_text(), write_text()

### Community 13 - "SCOPE.md"
Cohesion: 0.15
Nodes (6): Decisão #1 — graphify-required, Decisão #15 — survey-removed, Decisão #19 — specialist-routing, Decisão #22 — anti-patterns, Decisão #23 — hide-from-git, Decisão #28 — debugging-python

### Community 17 - "SCOPE.md"
Cohesion: 0.22
Nodes (8): Convenções herdadas do mattpocock/skills, Decisões registradas, Em aberto (próximos pontos a grillar), Fora de escopo (por enquanto), Layout atual do repositório, Objetivo do projeto, Planejado (anunciado, ainda não grillado), Projeto

### Community 18 - "Testing Python"
Cohesion: 0.07
Nodes (25): anyio, declared by the project, Async tests, Neither: `asyncio.run` inside a sync test, pytest-asyncio, unittest, Closing a gap, Coverage of the change, Measuring (+17 more)

### Community 26 - "RelayAI"
Cohesion: 0.13
Nodes (14): Calling skills, Credits, Graphify 0.9.94 or newer, How it works, Installation, Node.js 22 or newer, Prerequisites, RelayAI (+6 more)

### Community 32 - "Python code style"
Cohesion: 0.10
Nodes (20): 0. Formatting and checks (ruff), 1. Imports, 2. Order of methods inside classes, 3. Order of variables, constants and attributes, 4. Hardcoded dictionaries (payloads / API parameters), 5. Type hints, 6. Comments and docstrings, 7. Exception handling (+12 more)

### Community 35 - "How you build"
Cohesion: 0.10
Nodes (19): Application and composition root, Async, Auditing, Be emphatic, Before you write code, Conversation management, Debugging, Errors (+11 more)

### Community 64 - "RelayAI"
Cohesion: 0.20
Nodes (9): Agent skills, Antes de fazer qualquer coisa, Convenções, Desenvolvimento da CLI, Domain docs, Issue tracker, Por onde continuar agora, RelayAI (+1 more)

### Community 71 - "How you build"
Cohesion: 0.10
Nodes (20): Agents and tools, Artifacts and large data, Auditing, Be emphatic, Before you write code, Debugging, Dependencies, Execution (+12 more)

### Community 73 - "Auditing code"
Cohesion: 0.09
Nodes (19): Inventory, Profile: FastAPI, Versions, Where to look, Inventory, Profile: LangGraph and LangChain, Versions, Where to look (+11 more)

### Community 90 - "Domain Docs"
Cohesion: 0.29
Nodes (6): Before exploring, read these, Domain Docs, File structure, Flag decision conflicts, Recording decisions, Use the glossary's vocabulary

### Community 99 - "Issue tracker: Local Markdown"
Cohesion: 0.33
Nodes (5): Conventions, Issue tracker: Local Markdown, Wayfinding operations, When a skill says "fetch the relevant ticket", When a skill says "publish to the issue tracker"

## Knowledge Gaps
- **1 isolated node(s):** `relay-ai`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 364 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **192 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Decisão #55 — pr-blast-radius` connect `cli.py` to `install.py`?**
  _High betweenness centrality (0.090) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `install()` (e.g. with `Decisão #55 — pr-blast-radius` and `Platform`) actually correct?**
  _`install()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `relay-ai` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Launch and attach` be split into smaller, more focused modules?**
  _Cohesion score 0.048625792811839326 - nodes in this community are weakly interconnected._
- **Why does `install()` connect `install.py` to `content.py`, `graphify.py`, `cli.py`, `mcp.py`?**
  _High betweenness centrality (0.051) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `SetupError` (e.g. with `main()` and `is_git_repository()`) actually correct?**
  _`SetupError` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `cli.py` be split into smaller, more focused modules?**
  _Cohesion score 0.1477832512315271 - nodes in this community are weakly interconnected._