# Decisão #18 — langchain-docs-mcp

> O `langgraph-expert` consulta a doc oficial em tempo real via MCP (`docs-langchain`, `reference-langchain`), configurados pelo `init`.

**Status:** Fechado

O `langgraph-expert` consulta a **documentação oficial em tempo real via MCP**: `docs-langchain` (`https://docs.langchain.com/mcp`, guias de LangChain/LangGraph/LangSmith) e `reference-langchain` (`https://reference.langchain.com/mcp`, referência de API), servidores oficiais da LangChain. O `init` os acrescenta ao `.vscode/mcp.json` do projeto (lista em `src/relay_ai/assets/mcp.json`), preservando o que já estiver no arquivo e sem sobrescrever servidores de mesmo nome.
