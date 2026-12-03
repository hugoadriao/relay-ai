# Decisão #13 — graphifyignore

> Skills e agentes instalados entram no `.graphifyignore`, para não poluir o grafo com conteúdo que não é do dev.

**Status:** Fechado — pastas agora: `.agents/skills/` e a pasta de agentes de cada plataforma (#30)

As skills e agentes copiados para `.github/skills/` e `.github/agents/` ficam **fora do grafo**: o `init` acrescenta essas pastas ao `.graphifyignore` do projeto (mecanismo do próprio Graphify, sintaxe de `.gitignore`) antes de construir o grafo. Só acrescenta a linha se ela não existir e nunca reescreve o que já está no arquivo. Motivo: sem isso, num projeto de teste com um arquivo de código, 359 dos 364 nós vinham das skills e os agentes "descobririam" as skills em vez do código do dev.
