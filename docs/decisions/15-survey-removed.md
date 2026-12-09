# Decisão #15 — survey-removed

> Skill `survey` removida: `init`, hooks e `/graphify --update` já cobrem o papel.

**Status:** Fechado

A skill `survey` foi **removida**: o setup inicial é do `relay-ai init` (#10), a atualização automática é dos hooks do Graphify (#12) e o refresh manual é o `/graphify --update` / `graphify update .` nativo — mantê-la seria reimplementar o Graphify (#8, #11). Consequência: o RelayAI fica temporariamente sem conteúdo próprio, só instalando e configurando as dependências, até os itens de "Planejado" existirem.
