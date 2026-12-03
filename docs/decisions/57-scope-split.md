# Decisão #57 — scope-split

> O `SCOPE.md` é um índice com uma linha por decisão; o texto completo de cada uma fica em `docs/decisions/NN-slug.md`, lido sob demanda.

**Status:** Fechado

**Motivo.** O `SCOPE.md`, importado pelo `CLAUDE.md`, chegou a 100,4k caracteres (limite de 40k do Claude Code para arquivos de memória), ~93k deles na tabela de decisões. Parte do volume é histórico (medições, "Testado de ponta a ponta") que não precisa estar no contexto de toda sessão.

**Decisão.** (1) O `SCOPE.md` mantém as seções de visão geral e uma tabela-índice: número (com link), a regra em uma ou duas frases e o status. (2) O texto completo de cada decisão, como estava na tabela (decisão e status), fica em `docs/decisions/NN-slug.md`. (3) Decisões revogadas sem consequência (#2, #4, #5, #7, #27) ficam só com a linha do índice; o texto original está no histórico do git. (4) **Decisão nova**: uma linha no índice e um arquivo em `docs/decisions/`; ao revisar uma decisão, atualizar o status no índice e no arquivo. (5) O `CLAUDE.md` e o `docs/agents/domain.md` mandam ler o índice e abrir o arquivo da decisão antes de mexer na área dela. Nenhuma decisão anterior foi alterada, só movida.

**Descartados.** Tirar o `@SCOPE.md` do `CLAUDE.md` (o agente deixaria de ver as decisões sem ler o arquivo, ~25k tokens por leitura); comprimir o texto no próprio arquivo (cortar 60% apagaria justificativas que evitam reabrir decisões fechadas).
