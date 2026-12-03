# Decisão #21 — langgraph-content

> Conteúdo do `langgraph-expert`: Graph API, async de ponta a ponta, TypedDict + reducers, TDD, checkpointer + `interrupt()`, doc via MCP, postura enfática.

**Status:** Fechado (postura detalhada em #22; regras de construção ampliadas por #34)

Conteúdo do `langgraph-expert`: **Graph API (`StateGraph`)**, foco em projetos **FastAPI** e portanto **async de ponta a ponta** (nós `async def`, invocação do grafo sempre `ainvoke`/`astream`, nunca `invoke` síncrono dentro de código async); state em **`TypedDict` + reducers** (`Annotated`). Disciplinas sempre aplicadas: **TDD** via skill `tdd` do Matt; **checkpointer + `interrupt()`** sempre que houver humano no loop; **consultar a doc via MCP** (#18) antes de escrever código que dependa de API do LangGraph. Postura: quando detectar **anti-pattern** ou fuga das boas práticas de LangGraph/LangChain, é **enfático** — diz claramente que é um problema, explica a consequência concreta e mostra a forma correta de implementar a feature. Handoffs: **Revisar** (code-review do Matt no agente padrão), **Diagnosticar bug** (o próprio especialista com `diagnosing-bugs`) e **Especificar antes** (`/grill-me` no agente padrão). Ferramentas: `read`, `search`, `edit`, `execute`, `todos`, `vscode/askQuestions`, `docs-langchain/*`, `reference-langchain/*`.
