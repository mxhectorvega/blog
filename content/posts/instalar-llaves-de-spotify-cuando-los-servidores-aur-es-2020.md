---
title: "Instalar las llaves de Spotify cuando AUR está en mantenimiento"
date: 2020-10-05T00:01:12-06:00
draft: false
tags: ["arch linux", "aur", "spotify", "gpg"]
categories: ["guias"]
summary: "Cuando los servidores de AUR fallan, la instalación de Spotify se cae por las llaves GPG. Aquí la forma de importarlas a mano desde un keyserver que sí funciona."
---
Cuando los servidores de AUR están en mantenimiento, la instalación de Spotify desde AUR se cae porque no puede bajar las llaves GPG. La solución es importarlas a mano.

## Importar las llaves

```bash
gpg --keyserver keyserver.ubuntu.com --recv-keys 931FF8E79F0876134EDDBDCCA87FF9DF48BF1C90 2EBF997C15BDA244B6EBF5D84773BD5E130D1D45
```

Con eso ya puedes reintentar la instalación del paquete sin que se queje de firmas.

*Actualizado (2026): el keyserver `pool.sks-keyservers.net` que usaba la guía original está muerto desde 2021. Lo cambié por `keyserver.ubuntu.com`, que sigue en pie. Las llaves de Spotify son las mismas.*
