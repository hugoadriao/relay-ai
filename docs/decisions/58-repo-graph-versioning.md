# Decisão #58 — repo-graph-versioning

> No próprio repositório do RelayAI, `example/` fica fora do git e do grafo, e do `graphify-out/` só o grafo, o relatório e a memória são versionados.

**Status:** Fechado

**Motivo.** Com o `graphify-out/` inteiro sem rastreamento e o `example/` (projetos de referência para estudar LangGraph e FastAPI, fora do RelayAI) dentro do grafo, 1.406 dos 2.050 nós (69%) vinham dele, o `graph.json` tinha 2,3 MB e o `manifest.json` guardava horários de modificação da máquina de cada dev. Para o repositório do RelayAI vale o mesmo critério da #23 para o projeto do dev (o Graphify segue o padrão dele de versionar o grafo), mas só do que o time aproveita.

**Decisão.** (1) `example/` entra no `.gitignore` e no `.graphifyignore`: não é versionado e não vira nó do grafo. (2) No `.gitignore`, `graphify-out/*` é ignorado, com exceção de `graph.json` (o que os agentes consultam), `GRAPH_REPORT.md` (o resumo) e `memory/` (as memórias de exploração da #49, que chegam ao time pelo commit). Ficam de fora o `cache/`, o `manifest.json`, os `.graphify_*` (estado da build), o `graph.html` (regenerável) e os derivados da memória (`reflections/LESSONS.md`, `.graphify_learning.json`), pelo mesmo motivo da #49. (3) O grafo é atualizado com `graphify update .` (só código, sem LLM, #54) e, quando o conjunto de comunidades muda, os nomes são refeitos com `graphify label .`, que usa LLM; o resultado vai num commit próprio. Medido: o grafo sem o `example/` ficou com 618 nós e o `graph.json` com 446 KB.

**Fora.** Esta decisão vale para o repositório do RelayAI; o `init` não muda (#23 continua valendo para o projeto do dev).
