---
title: "Eliminar paquetes huérfanos en Arch Linux"
date: 2020-10-04T23:35:03-06:00
draft: false
tags: ["arch linux", "pacman", "mantenimiento"]
categories: ["guias"]
summary: "Cómo limpiar con un solo comando las dependencias que pacman deja atrás y que ya no usa nadie."
---
## El problema de los huérfanos

Cada vez que instalas y desinstalas cosas en Arch, pacman puede dejar atrás dependencias que ya no usa nadie. Con el tiempo se acumulan y ocupan espacio sin motivo.

## Un comando y listo

```bash
sudo pacman -Rns $(pacman -Qtdq)
```

- `pacman -Qtdq` lista los paquetes que entraron como dependencia y ya no son requeridos por nada.
- `-Rns` los elimina: `-R` de forma recursiva, `-n` borrando también su configuración y `-s` junto con sus dependencias.

## Antes de ejecutarlo

Si quieres ver qué se va a borrar sin tocar nada:

```bash
pacman -Qtdq
```

Ojo: si no hay huérfanos, el comando falla con un `target not found`. En ese caso no hay nada que limpiar.
