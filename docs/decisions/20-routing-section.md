# Decisão #20 — routing-section

> A instrução de #19 vive numa seção `relay-ai` delimitada por marcadores no `copilot-instructions.md`, gerada do frontmatter dos agentes.

**Status:** Fechado — no OpenCode a mesma seção vai para o `AGENTS.md` (#30)

A instrução de #19 fica numa **seção própria do `.github/copilot-instructions.md`** (carregado pelo Copilot em toda conversa), delimitada por marcadores `<!-- relay-ai:start -->`/`<!-- relay-ai:end -->`: o `init` a cria ou substitui só entre os marcadores, sem tocar no resto do arquivo (como a seção do Graphify). A lista de especialistas é gerada do frontmatter (`name`, `description`) dos agentes em `assets/agents/` — nada fixo no código.
