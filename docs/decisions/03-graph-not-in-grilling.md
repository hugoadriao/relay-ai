# Decisão #3 — graph-not-in-grilling

> O grafo não alimenta sozinho uma sessão de grilling; fica como artefato consultado sob demanda.

**Status:** Revisto por #11: os agentes consultam o grafo **sempre** para descoberta; o que continua proibido é injetar o grafo automaticamente numa sessão de grilling

O resultado de `survey`/`gap-watch` **não** alimenta automaticamente uma sessão de grilling/escopo. Fica como artefato à parte (`graph.json` / `GRAPH_REPORT.md`, gerados pelo próprio Graphify), consultado sob demanda por quem precisar.
