# Graph Report - relay-ai  (2026-12-03)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 856 nodes · 1392 edges · 203 communities (47 shown, 156 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 97 edges (avg confidence: 0.88)
- Token cost: 127,534 input · 2,631 output

## Graph Freshness
- Built from commit: `1be3317c`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- CLI Install Commands
- Git Exclude Blocks
- Debugging Python Guide
- LangGraph Expert Patterns
- Early Decision Records
- FastAPI Expert Agent
- CLI Ownership and Hiding
- LangGraph Expert Spec
- SCOPE Decision Index
- Platforms and Git Hiding
- README Installation Guide
- Python Style Rules
- Debugging and Writing Decisions
- Debugging Delegation and Testing
- Exploration Memory and Freshness
- Testing Python Skill
- Credits and Open Standards
- Debugger Token Economy
- Project CLAUDE.md Guide
- Pending Validation Work
- Project Overview and Routing
- Specialist Routing Platforms
- LangGraph Build Patterns
- Service and Prompt Injection
- Specialist Agent Decisions
- Project Banner Artwork
- Anti-Pattern Judgment
- MCP Debugger Cache
- SCOPE Document Sections
- Async Testing Tools
- Graphify Per Platform
- FastAPI Skill and ADRs
- Python Import Conventions
- Domain Docs Guide
- Runtime Dependencies and Artifacts
- Specialist Boundary Necessity
- WebSocket and SSE
- Graphify Min Version
- Hermetic Test Environment
- Local Issue Tracker
- Auditing LangGraph Decision
- Fix Cause Not Symptom
- No Grilling Skill
- Change Coverage Measurement
- Windows Long Paths
- Matt Skills From Main
- Update and Uninstall
- Reload Editor Guidance
- SCOPE Split Decision
- FastAPI Anti-Patterns
- Absolute Imports Rule
- Comments and Docstrings
- Triage Labels
- Repository Layout Notes
- Human-in-the-Loop Checkpointing
- RelayAI Installer
- Windows Long Paths

## God Nodes (most connected - your core abstractions)
1. `install()` - 37 edges
2. `SetupError` - 31 edges
3. `Platform` - 29 edges
4. `Testing Python` - 22 edges
5. `uninstall()` - 21 edges
6. `Debugging Python` - 20 edges
7. `Auditing code` - 20 edges
8. `SCOPE.md decision index (#1-#58)` - 19 edges
9. `info()` - 18 edges
10. `langgraph-expert agent` - 18 edges

## Surprising Connections (you probably didn't know these)
- `Decisão #49 — exploration-memory` --references--> `main()`  [INFERRED]
  docs/decisions/49-exploration-memory.md → src/relay_ai/cli.py
- `Exploration memory` --references--> `main()`  [INFERRED]
  README.md → src/relay_ai/cli.py
- `Decision #17: langgraph-expert agent` --semantically_similar_to--> `langgraph-expert agent`  [INFERRED] [semantically similar]
  docs/decisions/17-langgraph-expert.md → README.md
- `Decision index treated as ADRs (no docs/adr/)` --semantically_similar_to--> `Decisions as ADRs in specialists`  [INFERRED] [semantically similar]
  docs/agents/domain.md → README.md
- `Decision #10: per-project uvx install` --semantically_similar_to--> `relay-ai init (7 steps)`  [INFERRED] [semantically similar]
  docs/decisions/10-uvx-install.md → README.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **mattpocock/skills configuration for developing RelayAI** — docs_agents_domain_decision_index_as_adr, docs_agents_issue_tracker_local_markdown, docs_agents_triage_labels_vocabulary [EXTRACTED 0.95]
- **RelayAI own agents and skills** — readme_langgraph_expert, readme_fastapi_expert, docs_decisions_28_debugging_python_skill, readme_writing_python, readme_testing_python, readme_auditing_code [EXTRACTED 0.95]
- **Anti-pattern categories judged by the langgraph-expert** — docs_decisions_22_anti_patterns_symptomatic_fix, docs_decisions_22_anti_patterns_dead_redundant_code, docs_decisions_22_anti_patterns_over_engineering, docs_decisions_22_anti_patterns_langgraph_misuse [EXTRACTED 1.00]
- **auditing-code skill with profiles and report template** — src_relay_ai_assets_skills_auditing_code_skill_auditing_code, src_relay_ai_assets_skills_auditing_code_profiles_fastapi_profile, src_relay_ai_assets_skills_auditing_code_profiles_langgraph_profile, src_relay_ai_assets_skills_auditing_code_report_template_report_template [EXTRACTED 1.00]
- **debugging-python skill and its on-demand references** — src_relay_ai_assets_skills_debugging_python_skill_debugging_python, src_relay_ai_assets_skills_debugging_python_langgraph_debugging_langgraph_graphs, src_relay_ai_assets_skills_debugging_python_asyncio_debugging_asyncio, src_relay_ai_assets_skills_debugging_python_performance_debugging_performance_and_memory, src_relay_ai_assets_skills_debugging_python_environment_debugging_the_environment, src_relay_ai_assets_skills_debugging_python_launch_and_attach_launch_and_attach [EXTRACTED 1.00]
- **Graphify instruction subsections in the relay-ai section (freshness, memory, blast radius)** — docs_decisions_54_graph_freshness, docs_decisions_49_exploration_memory, docs_decisions_55_pr_blast_radius [EXTRACTED 1.00]
- **langgraph-expert construction rules (patterns, output/artifacts, injection, prompts)** — docs_decisions_34_langgraph_build_patterns, docs_decisions_35_structured_output_artifacts, docs_decisions_36_service_injection, docs_decisions_37_prompt_organization [EXTRACTED 1.00]
- **Per-platform adapters under the open-standard principle** — docs_decisions_30_platforms_agent_single_source, docs_decisions_30_platforms_mcp_neutral_format, docs_decisions_30_platforms_graphify_per_platform [EXTRACTED 1.00]
- **fastapi-expert design: agent, WebSocket patterns, ruff FAST rules** — docs_decisions_42_fastapi_expert, docs_decisions_43_websocket_sse, docs_decisions_45_ruff_fast_rules, src_relay_ai_assets_agents_fastapi_expert [INFERRED 0.85]
- **Scope-then-handoff workflow** — github_assets_relayai_banner_light_question_step, github_assets_relayai_banner_light_document_step, github_assets_relayai_banner_light_layers_step, github_assets_relayai_banner_light_handoff_baton, github_assets_relayai_banner_light_code_step [INFERRED 0.85]
- **Graphify integration decisions (required, default behavior, hooks, ignore)** — docs_decisions_01_graphify_required_decision, docs_decisions_11_graphify_default_decision, docs_decisions_12_graphify_hooks_decision, docs_decisions_13_graphifyignore_decision [INFERRED 0.85]
- **mcp-debugger decisions: cache warming, official skill, delegation, launch/attach** — docs_decisions_41_mcp_debugger_cache, docs_decisions_46_mcp_debugger_skill, docs_decisions_47_debugging_delegates, docs_decisions_48_launch_attach [INFERRED 0.85]
- **Python discipline skills used by all agents** — src_relay_ai_assets_skills_writing_python_skill_writing_python, src_relay_ai_assets_skills_testing_python_skill_testing_python, src_relay_ai_assets_skills_debugging_python_skill_debugging_python [INFERRED 0.85]

## Communities (203 total, 156 thin omitted)

### Community 0 - "CLI Install Commands"
Cohesion: 0.07
Nodes (67): Decisão #55 — pr-blast-radius, _ask_platforms(), _init_platforms(), main(), _next_steps(), _report_update(), _run(), _skill_call() (+59 more)

### Community 1 - "Git Exclude Blocks"
Cohesion: 0.12
Nodes (38): read_block(), remove_block(), upsert_block(), confirm(), _exclude_file(), exclude_from_git(), excluded_paths(), _git() (+30 more)

### Community 2 - "Debugging Python Guide"
Cohesion: 0.05
Nodes (44): Async end to end and shared stateless nodes, Common causes, Debugging asyncio, The program hangs, Turn on asyncio debug mode, Catalog template, Projections, conditional breakpoints and logpoints, Using the debugger sparingly (+36 more)

### Community 3 - "LangGraph Expert Patterns"
Cohesion: 0.05
Nodes (45): Read and offer ADRs (domain-modeling), langgraph-expert agent, Artifacts as references, bytes in object storage, Be emphatic, Single composition root and runtime context, Boundary with fastapi-expert, Is this code needed?, Judging the code: anti-patterns (+37 more)

### Community 4 - "Early Decision Records"
Cohesion: 0.07
Nodes (14): Decisão #1 — graphify-required, Decisão #3 — graph-not-in-grilling, Decisão #6 — english-names, Decisão #8 — dont-reimplement, Decisão #9 — readme-credits, Decisão #10 — uvx-install, Decisão #11 — graphify-default, Decisão #12 — graphify-hooks (+6 more)

### Community 5 - "FastAPI Expert Agent"
Cohesion: 0.10
Nodes (20): Application and composition root, Async, Auditing, Be emphatic, Before you write code, Lifespan as composition root, Conversation management, Debugging (+12 more)

### Community 6 - "CLI Ownership and Hiding"
Cohesion: 0.14
Nodes (15): CLI development conventions, Decision #13: installed skills/agents in .graphifyignore, relay-ai uninstall command, relay-ai update command, Hiding installed files via .git/info/exclude, Graphify, Graphify minimum version 0.9.94 with upgrade offer, Manifest .github/relay-ai.json (+7 more)

### Community 7 - "LangGraph Expert Spec"
Cohesion: 0.12
Nodes (15): Agents and tools, Artifacts and large data, Auditing, Before you write code, Debugging, Dependencies, Execution, Flow and streaming (+7 more)

### Community 8 - "SCOPE Decision Index"
Cohesion: 0.25
Nodes (12): GLOSSARY.md (created lazily by domain-modeling), Decision #1: Graphify is mandatory, Decision #3: graph does not auto-feed grilling, Decision #6: English names, Decision #8: do not reimplement what exists, Decision #10: per-project uvx install, Decision #11: Graphify default behavior, Decision #12: Graphify git hooks update the graph (+4 more)

### Community 9 - "Platforms and Git Hiding"
Cohesion: 0.15
Nodes (9): Decisão #23 — hide-from-git, relay-ai block in .git/info/exclude, Graphify files stay visible in git, Single-source agent rendered per platform, Agent Skills standard (.agents/skills/), AGENTS.md standard, Graphify integration per platform, Neutral MCP config translated per platform (+1 more)

### Community 10 - "README Installation Guide"
Cohesion: 0.15
Nodes (12): Calling skills, Graphify 0.9.94 or newer, Installation, Node.js 22 or newer, Prerequisites, RelayAI, Troubleshooting, Uninstalling (+4 more)

### Community 11 - "Python Style Rules"
Cohesion: 0.15
Nodes (12): 0. Formatting and checks (ruff), 2. Order of methods inside classes, 3. Order of variables, constants and attributes, 4. Hardcoded dictionaries (payloads / API parameters), 5. Type hints, 7. Exception handling, Generics: type parameter syntax (PEP 695), Let ruff check what it can (+4 more)

### Community 12 - "Debugging and Writing Decisions"
Cohesion: 0.17
Nodes (7): Decisão #28 — debugging-python, Decisão #31 — mcp-debugger, Code always in English, Decisão #39 — writing-python, PEP 695 generics instead of TypeVar/Generic, Ruff verifies what it can (I, TID252, ANN, UP, E722, BLE001, B904, PGH), writing-python skill (default Python style)

### Community 13 - "Debugging Delegation and Testing"
Cohesion: 0.17
Nodes (8): Decisão #47 — debugging-delegates, Debugging catalog docs/agents/debugging.md, Own compose override file, never editing the project compose, Decisão #48 — launch-attach, Accidental cost in tests, 100% line and branch coverage of the change, Decisão #52 — testing-python, Hermetic tests (pass with empty .env)

### Community 14 - "Exploration Memory and Freshness"
Cohesion: 0.21
Nodes (7): Graphify memory cycle (save-result, reflect, LESSONS.md), Decisão #49 — exploration-memory, Decisão #54 — graph-freshness, Never use --force on refused update, graphify update . contract (start of task, after editing code), Decision #58: repo graph versioning, Version only graph.json, GRAPH_REPORT.md and memory/; ignore example/

### Community 15 - "Testing Python Skill"
Cohesion: 0.17
Nodes (11): Cost: each test pays only for what it verifies, Hermetic: tests own their configuration, How the tests are written, Precedence, Report, Testing Python, Test tool tiers by declared dependencies, Tools: what the project declares (+3 more)

### Community 16 - "Credits and Open Standards"
Cohesion: 0.18
Nodes (10): Decision #9: mandatory README Credits, Decision #17: langgraph-expert agent, Decision #18: LangChain docs via MCP, Agent Skills open standard (SKILL.md), AGENTS.md open standard, Credits, Official FastAPI agent skill, LangChain docs MCP servers (+2 more)

### Community 17 - "Debugger Token Economy"
Cohesion: 0.22
Nodes (8): debugging-python skill, Token economy in debugging (projections), debugpy attach mode via uv run --with, mcp-debugger 0.25.1 (stdio, pinned), debugpy, MCP blocked fallback and npm cache warm-up, mcp-debugger, Node.js 22+ prerequisite

### Community 18 - "Project CLAUDE.md Guide"
Cohesion: 0.20
Nodes (9): Agent skills, Antes de fazer qualquer coisa, Convenções, Desenvolvimento da CLI, Domain docs, Issue tracker, Por onde continuar agora, RelayAI (+1 more)

### Community 19 - "Pending Validation Work"
Cohesion: 0.49
Nodes (10): Pending work (validation checklists), Decisions as ADRs in specialists, auditing-code skill, Exploration memory, fastapi-expert agent, langgraph-expert agent, testing-python skill, writing-python skill (+2 more)

### Community 20 - "Project Overview and Routing"
Cohesion: 0.22
Nodes (8): RelayAI (project overview), Local Markdown issue tracker (.scratch/), Wayfinding operations (map, child ticket, frontier, claim, resolve), Triage label vocabulary (five roles), How it works, mattpocock/skills, RelayAI (README), Project objective (mattpocock-like scoping skills, Copilot + OpenCode focus)

### Community 21 - "Specialist Routing Platforms"
Cohesion: 0.22
Nodes (5): Decisão #19 — specialist-routing, Decisão #20 — routing-section, relay-ai section delimited by markers in copilot-instructions.md, Decisão #30 — platforms, --platform copilot/opencode/both flag

### Community 22 - "LangGraph Build Patterns"
Cohesion: 0.20
Nodes (6): State as TypedDict + reducers, Configuration is data (specs + factory + single registry), Decisão #34 — langgraph-build-patterns, Explicit deterministic reducers and immutable state updates, Functions by default, classes only when justified, LLM only where there is a decision

### Community 23 - "Service and Prompt Injection"
Cohesion: 0.20
Nodes (6): Single composition root in FastAPI lifespan, Construction (graph factory) vs execution (runtime context), Decisão #36 — service-injection, Analyze project prompt convention before writing prompts, Decisão #37 — prompt-organization, One Markdown file per prompt, loaded once

### Community 24 - "Specialist Agent Decisions"
Cohesion: 0.24
Nodes (6): Decisão #42 — fastapi-expert, Decisão #44 — auditing-code, Per-framework audit profiles (langgraph, fastapi), One report per profile in docs/audits, Decisão #51 — adrs, domain-modeling skill (mattpocock) records ADRs in docs/adr

### Community 25 - "Project Banner Artwork"
Cohesion: 0.27
Nodes (9): RelayAI project banner (light theme), Code hexagon </> (implementation), Document hexagon (spec), Orange glowing baton (relay handoff to specialists), Faint network graph background (knowledge graph motif), Stacked layers hexagon (tickets/plan), Question mark hexagon (scoping and interrogation), RelayAI wordmark (Relay in dark navy, AI in cyan) (+1 more)

### Community 26 - "Anti-Pattern Judgment"
Cohesion: 0.22
Nodes (5): Decisão #21 — langgraph-content, Dead/redundant code, Decisão #22 — anti-patterns, LangGraph misuse, Over-engineering (speculative generality)

### Community 27 - "MCP Debugger Cache"
Cohesion: 0.22
Nodes (6): Decisão #41 — mcp-debugger-cache, Missing Node is a warning, not an abort, update refreshes MCP entries RelayAI added, Decisão #46 — mcp-debugger-skill, Version declared in one place (assets/mcp.json version field), Skill downloaded from the GitHub tag matching the configured version

### Community 28 - "SCOPE Document Sections"
Cohesion: 0.22
Nodes (8): Convenções herdadas do mattpocock/skills, Decisões registradas, Em aberto (próximos pontos a grillar), Fora de escopo (por enquanto), Layout atual do repositório, Objetivo do projeto, Planejado (anunciado, ainda não grillado), Projeto

### Community 29 - "Async Testing Tools"
Cohesion: 0.22
Nodes (5): anyio, declared by the project, Async tests, Neither: `asyncio.run` inside a sync test, pytest-asyncio, unittest

### Community 30 - "Graphify Per Platform"
Cohesion: 0.25
Nodes (5): Decisão #40 — graphify-per-platform, Graphify git hooks kept (graphify hook install), graphify install --platform opencode, Decisão #50 — opencode-skills, Platform.skill_prefix (/ for Copilot, @ for OpenCode)

### Community 31 - "FastAPI Skill and ADRs"
Cohesion: 0.25
Nodes (6): Official FastAPI skill shipped in the package (FastAPI >= 0.134), Decisão #45 — ruff-fast-rules, Ruff FAST001-FAST003 rules, Specialists read ADRs first and offer ADRs in English with dev consent, Before you write code steps (official skill, versions, ADRs, ticket), Subagent report contents

### Community 32 - "Python Import Conventions"
Cohesion: 0.25
Nodes (7): Imports in three blocks, always absolute, English only, Alphabetical order of methods, constants and attributes, Precedence, ruff configuration and rule mapping, Native type hints and PEP 695 generics, writing-python skill

### Community 33 - "Domain Docs Guide"
Cohesion: 0.29
Nodes (6): Before exploring, read these, Domain Docs, File structure, Flag decision conflicts, Recording decisions, Use the glossary's vocabulary

### Community 34 - "Runtime Dependencies and Artifacts"
Cohesion: 0.29
Nodes (6): Dependencies via runtime (context_schema, ToolRuntime), artifact_id validated against conversation catalog, Large data in object storage, reference in typed state catalog, Tool parameters vs runtime context, Context passed once at ainvoke/astream, Fixed parts at construction, runtime parts via @dynamic_prompt

### Community 35 - "Specialist Boundary Necessity"
Cohesion: 0.29
Nodes (5): Boundary between fastapi-expert and langgraph-expert, Decisão #56 — necessity-check, Is this code needed? procedure (what, why, who covers, verdict), Verdicts: Needed, Fed the wrong way, Replace, Remove, Where fastapi-expert stops and langgraph-expert starts

### Community 36 - "WebSocket and SSE"
Cohesion: 0.29
Nodes (6): Decisão #43 — websocket-sse, Handshake checks before accept (auth, Origin, subprotocol, 1008), asyncio.TaskGroup with reader and runner tasks, Typed protocol (Pydantic discriminated union, TypeAdapter), Conversation management is a product decision, Real time: WebSockets and SSE rules

### Community 37 - "Graphify Min Version"
Cohesion: 0.29
Nodes (3): Decisão #53 — graphify-min-version, Interactive offer to upgrade Graphify (uv tool install graphifyy@latest), graphify affected --relation calls and god-nodes

### Community 38 - "Hermetic Test Environment"
Cohesion: 0.33
Nodes (7): Autouse hermetic_environment fixture, Each test sets what it uses, Hermetic tests: configuration and environment, Known loaders, Testing a configuration requirement, The suite switches the real environment off, Hermetic tests

### Community 39 - "Local Issue Tracker"
Cohesion: 0.33
Nodes (5): Conventions, Issue tracker: Local Markdown, Wayfinding operations, When a skill says "fetch the relevant ticket", When a skill says "publish to the issue tracker"

### Community 40 - "Auditing LangGraph Decision"
Cohesion: 0.33
Nodes (4): Decisão #38 — auditing-langgraph, Reaudit compares by slug, Audit report structured by problem with stable slugs, auditing-langgraph skill (later auditing-code langgraph profile)

### Community 41 - "Fix Cause Not Symptom"
Cohesion: 0.40
Nodes (3): Symptomatic fix, Decisão #35 — structured-output-artifacts, Structured output when code consumes the response

### Community 42 - "No Grilling Skill"
Cohesion: 0.40
Nodes (3): Decisão #25 — no-grilling-skill, mattpocock grill-me/grilling skill, Handoff: correctness brought to conversation, structural via grilling

### Community 43 - "Change Coverage Measurement"
Cohesion: 0.40
Nodes (4): Closing a gap, Coverage of the change, Measuring, Reading the report against the change

### Community 49 - "FastAPI Anti-Patterns"
Cohesion: 0.67
Nodes (3): FastAPI anti-pattern categories, Be emphatic posture, Tie-break rule: correctness fixed, structural changes need agreement

### Community 50 - "Absolute Imports Rule"
Cohesion: 0.67
Nodes (3): 1. Imports, Absolute imports, never relative, Before importing, check the project "root"

### Community 51 - "Comments and Docstrings"
Cohesion: 0.67
Nodes (3): 6. Comments and docstrings, Docstrings follow the same rule, Tool directives are not comments

## Knowledge Gaps
- **83 isolated node(s):** `relay-ai`, `PyYAML`, `Code always in English`, `PEP 695 generics instead of TypeVar/Generic`, `Ruff verifies what it can (I, TID252, ANN, UP, E722, BLE001, B904, PGH)` (+78 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 459 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **156 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Decisão #55 — pr-blast-radius` connect `CLI Install Commands` to `Graphify Min Version`?**
  _High betweenness centrality (0.098) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `install()` (e.g. with `Decisão #55 — pr-blast-radius` and `Platform`) actually correct?**
  _`install()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `relay-ai`, `PyYAML`, `Code always in English` to the rest of the system?**
  _83 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `CLI Install Commands` be split into smaller, more focused modules?**
  _Cohesion score 0.06990116801437556 - nodes in this community are weakly interconnected._
- **Why does `install()` connect `CLI Install Commands` to `Git Exclude Blocks`?**
  _High betweenness centrality (0.053) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `SetupError` (e.g. with `main()` and `is_git_repository()`) actually correct?**
  _`SetupError` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `Git Exclude Blocks` be split into smaller, more focused modules?**
  _Cohesion score 0.11901306240928883 - nodes in this community are weakly interconnected._