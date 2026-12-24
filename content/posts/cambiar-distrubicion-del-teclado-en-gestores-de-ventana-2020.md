---
title: "Cambiar distrubicion del teclado en gestores de ventanas para Xorg en Arch Linux"
date: 2020-10-05T00:06:16-06:00
draft: true
tags: ["arch", "x11"]
categories: ["guias"]
summary: "CAMBIAR DISTRUBICION DEL TECLADO EN GESTORES DE VENTANAS PARA XORG EN ARCH LINUX Teclado temporal en español…"
---
Teclado temporal en español

```
setxkbmap -layout es
```

Teclado temporal en latino

```
setxkbmap -layout latam
```

Teclado permanente en latino

```
localectl set-x11-keymap latam
```

Teclado permanente en español

```
localectl set-x11-keymap es
```
