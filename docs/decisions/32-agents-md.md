# Decisão #32 — agents-md

> Sem `AGENTS.md` nem `CLAUDE.md`, o `init` cria um `AGENTS.md` vazio para o setup do Matt.

**Status:** Fechado

**`AGENTS.md` garantido para o setup do Matt.** Se o projeto não tem `AGENTS.md` nem `CLAUDE.md`, o `init` cria um `AGENTS.md` vazio: o `/setup-matt-pocock-skills` edita o arquivo que existe em vez de perguntar, e grava a configuração onde Copilot e OpenCode leem (o Copilot só lê `CLAUDE.md` com `chat.useClaudeMdFile` ligado). Não é preciso skill/agente de setup próprio: as outras perguntas do setup do Matt (tracker, labels, docs) são decisões genuínas do projeto. O `AGENTS.md` criado fica **escondido do git** como os demais arquivos que o `init` cria (#23); o `uninstall` só o apaga se ficar vazio.
