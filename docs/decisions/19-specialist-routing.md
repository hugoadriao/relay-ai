# Decisão #19 — specialist-routing

> Roteamento ticket → especialista por instrução: `**Specialist:**` no corpo do ticket, `/implement` delega como subagente. Sem modificar o Matt.

**Status:** Fechado

**Roteamento ticket → especialista sem modificar o Matt (#8) e sem comando próprio.** As skills do Matt leem o contexto do projeto, então o `init` informa os especialistas por instrução: o `to-tickets` acrescenta `**Specialist:** <agente>` ao corpo de cada ticket cujo núcleo é da especialidade (linha no corpo, não label — funciona em tracker local e no GitHub sem criar labels), e o `/implement`/`/implement-spec` delegam esses tickets ao agente indicado como **subagente**. Instrução é orientação ao modelo, não garantia: o primeiro teste real no VS Code valida se a delegação acontece; só se não for confiável cria-se um comando próprio de despacho.
