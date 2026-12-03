# Decisão #47 — debugging-delegates

> A `debugging-python` delega a mecânica do debugger à skill oficial; o debugger é para estado que só existe em execução.

**Status:** Fechado

**`debugging-python` delega a mecânica do debugger à skill oficial** (revisa #28). A `debugger.md` listava um `wait_for_stop` que **não existe** no mcp-debugger (extraídas as 28 ferramentas do pacote 0.25.1): saiu, e no lugar ficou o comportamento real (`start_debugging` devolve `paused` quando um breakpoint é atingido; depois de `continue_execution`, consulta-se `list_debug_sessions` em intervalos crescentes). A `debugger.md` ficou só com o que é nosso (economia de tokens: posicionamento, condições, logpoints, projeções), e a mecânica das ferramentas é da skill oficial. **Debugger × teste**: o debugger é para estado que só existe em execução (o que o banco, o LLM ou outro serviço devolveram); validar uma função pura é trabalho de teste, que fica como regressão. `evaluate_expression` só chama funções puras — efeitos colaterais (banco, HTTP, LLM) rodam de verdade no processo.
