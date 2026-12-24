---
title: "Cambiar la fuente de la consola en una live ISO y en el TTY"
date: 2020-10-05T00:22:37-06:00
draft: false
tags: ["arch linux", "consola", "tty", "setfont"]
categories: ["guias"]
summary: "Comandos setfont para ajustar la tipografía de la consola en el LiveCD de Arch y en un sistema ya instalado."
---
Cuando la consola se ve diminuta (o demasiado grande) en una live ISO o en un TTY, `setfont` es la herramienta más rápida para arreglarlo.

## Desde el LiveCD de Arch Linux

```bash
setfont Lat2-Terminus16
setfont ter-132n
```

## Desde el TTY de un sistema ya instalado

```bash
setfont latarcyrheb-sun32
setfont sun12x22
setfont solar24x32
```

Prueba cada una y quédate con la que mejor se adapte a tu monitor y a tu vista.
