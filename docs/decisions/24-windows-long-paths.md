# Decisão #24 — windows-long-paths

> Windows: o `init` aborta antes de instalar se `len(projeto) + 130 ≥ 260` com caminhos longos desligados.

**Status:** Fechado

**Caminhos longos no Windows são detectados antes de instalar.** Com `LongPathsEnabled` desligado (registro `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem`), o Graphify falha ao gravar o cache se o caminho passa de 260 caracteres — e o arquivo de cache mais longo fica ~128 caracteres abaixo da pasta do projeto (medido num caso real: projeto com 136 caracteres → 264). O `init` verifica **primeiro**, antes de qualquer instalação ou cópia: se `len(caminho do projeto) + 130 ≥ 260`, aborta explicando o problema e as duas soluções — (1) ligar os caminhos longos (comando PowerShell de administrador, abrir novo terminal) ou (2) mover/clonar o projeto para um caminho mais curto. Só no Windows e só com os caminhos longos desligados; nunca altera a configuração do sistema por conta própria.
