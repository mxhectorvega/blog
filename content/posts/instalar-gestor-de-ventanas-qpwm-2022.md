---
title: "Instalar gestor de ventanas qpwm"
date: 2022-04-10T20:36:15-06:00
draft: true
tags: ["arch", "x11", "git"]
categories: ["guias"]
summary: "INSTALAR GESTOR DE VENTANAS qpwm Depencencias: sudo pacman -Sy gcc make libx11 git Instalacion: git clone…"
---
Depencencias:

```
sudo pacman -Sy gcc make libx11 git
```

Instalacion:

```
git clone https://github.com/ssleert/qpwm ; cd qpwm ; sudo make clean install
```

Nota: usualmente se usa con STerminal, Dmenu y Picom para los bordes redondos.

![Instalar gestor de ventanas qpwm](/images/telegram/photo_143@10-04-2022_20-36-15.jpg)
