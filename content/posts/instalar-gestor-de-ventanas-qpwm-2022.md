---
title: "Instalar el gestor de ventanas qpwm"
date: 2022-04-10T20:36:15-06:00
draft: false
tags: ["arch", "linux", "qpwm", "window manager"]
categories: ["guias"]
summary: "Dependencias e instalación de qpwm, un gestor de ventanas minimalista que suele acompañarse de STerminal, dmenu y picom."
---
`qpwm` es un gestor de ventanas minimalista. Antes de compilarlo necesitas las dependencias:

## Dependencias

```bash
sudo pacman -Sy gcc make libx11 git
```

## Instalación

```bash
git clone https://github.com/ssleert/qpwm ; cd qpwm ; sudo make clean install
```

**Nota:** normalmente se usa junto a STerminal, dmenu y picom, este último para los bordes redondeados.

![Instalar el gestor de ventanas qpwm](/images/telegram/photo_143@10-04-2022_20-36-15.jpg)
