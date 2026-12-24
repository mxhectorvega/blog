---
title: "Eliminar paquetes huérfanos en Arch Linux (limpiar basura)"
date: 2020-10-04T23:35:03-06:00
draft: true
tags: ["arch", "terminal"]
categories: ["guias"]
summary: "ELIMINAR PAQUETES HUÉRFANOS EN ARCH LINUX (LIMPIAR BASURA) Ejecutar la siguiente linea en terminal: sudo pacman -Rns…"
---
Ejecutar la siguiente linea en terminal:

```
sudo pacman -Rns $(pacman -Qtdq)
```
