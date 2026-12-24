---
title: "Cómo arreglar monitores desactivados o desconectados en bspwm"
date: 2020-10-05T17:52:40-06:00
draft: false
tags: ["bspwm", "arch linux", "monitores", "wm"]
categories: ["guias"]
summary: "Tres ajustes en bspwmrc para que bspwm elimine monitores fantasma, desconectados y solapados."
---
Si usas bspwm con más de un monitor, tarde o temprano te topas con esto: desconectas la pantalla externa y el escritorio se queda con un monitor fantasma, o los escritorios se solapan y ya no sabes cuál es cuál.

La solución está en el propio `bspwmrc`. Agrega estas tres líneas:

```bash
bspc config remove_disabled_monitors true
bspc config remove_unplugged_monitors true
bspc config merge_overlapping_monitors true
```

Qué hace cada una:

- `remove_disabled_monitors`: quita los monitores deshabilitados, es decir, los que ya no tienen escritorios.
- `remove_unplugged_monitors`: quita los monitores que ya no están conectados.
- `merge_overlapping_monitors`: fusiona los monitores cuyas áreas se solapan.

Ojo con el efecto secundario: al activar esto, los monitores desactivados desaparecen de la barra (lemonbar o polybar) y dejas de ver su nombre en la lista. Si los necesitas a la vista para reconfigurarlos, comenta las líneas mientras haces los ajustes.
