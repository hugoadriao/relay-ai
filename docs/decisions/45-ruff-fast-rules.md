# Decisão #45 — ruff-fast-rules

> Regras `FAST001`–`FAST003` do ruff entram no bloco proposto pela `writing-python`.

**Status:** Fechado

**Regras `FAST` do ruff na `writing-python`** (ajusta #39): `FAST001` (`response_model` redundante), `FAST002` (dependência sem `Annotated`) e `FAST003` (parâmetro da rota não usado) entram no `extend-select` proposto pela skill, num único bloco de configuração; só disparam em código FastAPI (testado: as três apontaram num exemplo, e o `src/` do RelayAI seguiu sem alertas). A skill oficial do FastAPI sugere ligar as regras do ruff para FastAPI.
