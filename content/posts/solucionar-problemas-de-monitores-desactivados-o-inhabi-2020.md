---
title: "Solucionar problemas de monitores desactivados o inhabilitados en bpwm en Arch Linux"
date: 2020-10-05T17:52:40-06:00
draft: true
tags: ["arch", "x11", "video"]
categories: ["guias"]
summary: "SOLUCIONAR PROBLEMAS DE MONITORES DESACTIVADOS O INHABILITADOS EN BPWM EN ARCH LINUX Agregar esto en el archivo…"
---
Agregar esto en el archivo bspwmrc:

```
bspc config remove_disabled_monitors true
bspc config remove_unplugged_monitors true
bspc config merge_overlapping_monitors true
```

Nota: esto eliminara de manera definitiva ver el nombre del los monitores desactivados observados en la bar: lemonbar o polybar
