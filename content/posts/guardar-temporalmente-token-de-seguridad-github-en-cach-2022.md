---
title: "Cómo guardar temporalmente tu token de GitHub en caché"
date: 2022-01-07T01:42:48-06:00
draft: false
tags: ["git", "github", "token", "seguridad"]
categories: ["guias"]
summary: "Evita escribir tu token de GitHub cada vez que hagas push, guardándolo temporalmente en caché con Git."
---
## Guarda el token en caché

Si ya clonaste o hiciste push a un repositorio tuyo, ejecuta este comando para que Git recuerde tu token temporalmente:

```bash
git config --global credential.helper cache
```

## Elimina el token de la caché

Si quieres borrar el token guardado, usa:

```bash
git config --global --unset credential.helper
git config --system --unset credential.helper
```
