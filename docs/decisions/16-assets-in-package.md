# Decisão #16 — assets-in-package

> Conteúdo próprio dentro do pacote, em `src/relay_ai/assets/`.

**Status:** Revisto por #30: skills vão para `.agents/skills/`; agentes têm fonte única `assets/agents/<nome>.md` renderizada por plataforma

O conteúdo próprio do RelayAI fica **dentro do pacote**, em `src/relay_ai/assets/` (substitui a pasta `skills/` da raiz citada em #10): `assets/skills/<nome>/SKILL.md` → `.github/skills/<nome>/` e `assets/agents/<nome>.agent.md` → `.github/agents/` (pasta e extensão que o VS Code lê para custom agents). Cada tipo é opcional: se a pasta não existir, o `init` só pula. Skills substituem a pasta inteira ao reinstalar; agentes sobrescrevem o arquivo.
