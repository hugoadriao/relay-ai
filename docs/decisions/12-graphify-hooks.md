# Decisão #12 — graphify-hooks

> Atualização do grafo é do Graphify (`graphify hook install` no `init`, em repositório git); `gap-watch` removido.

**Status:** Fechado — os hooks continuam instalados pelo `init`, mas só agem depois que o dev gera o grafo com `/graphify .` (#40); revisto por #54: o código não commitado que existe no início da tarefa e o que o agente escreve entram no grafo pelo `graphify update .` que os agentes rodam sob demanda

**Atualização do grafo é do Graphify**, via `graphify hook install` (hooks git post-commit/post-checkout: reextrai só os arquivos de código alterados, sem LLM), ligado pelo `init` quando o projeto é um repositório git. Por isso o `gap-watch` foi **removido**. Lacunas aceitas: código ainda não commitado só entra no grafo no próximo commit; mudanças em docs/imagens exigem `/graphify --update` manual.
