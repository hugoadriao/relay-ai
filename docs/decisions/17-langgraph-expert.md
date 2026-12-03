# Decisão #17 — langgraph-expert

> Agente `langgraph-expert`, especialista só em LangGraph (Python), na fase de implementação.

**Status:** Fechado — escopo estendido por #34 à camada LangChain que o grafo usa

Primeiro agente próprio: **`langgraph-expert`**, especialista **só em LangGraph** (Python). LangChain entra só como apoio ao que o LangGraph usa, não como escopo próprio. Entra no fluxo do mattpocock/skills na fase de **implementação**: o planejamento (`grill-me` → `to-spec` → `to-tickets`) continua com as skills do Matt, e as partes LangGraph são implementadas pelo especialista, que usa as skills de debug (`diagnosing-bugs` do Matt + as skills de debug Python do RelayAI, quando existirem). Mecanismo de roteamento: ver "Planejado".
