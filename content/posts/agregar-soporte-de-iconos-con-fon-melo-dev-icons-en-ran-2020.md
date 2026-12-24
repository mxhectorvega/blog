---
title: "Agregar soporte de iconos con fon melo dev-icons en ranger clonado en Arch Linux"
date: 2020-10-05T00:11:38-06:00
draft: true
tags: ["arch", "terminal", "git"]
categories: ["guias"]
summary: "AGREGAR SOPORTE DE ICONOS CON FON MELO DEV-ICONS EN RANGER CLONADO EN ARCH LINUX 1. Clonar repositorio y copiar…"
---
1. Clonar repositorio y copiar configuraciones al directorio ranger

```
git clone https://github.com/alexanderjeurissen/ranger_devicons ~/.config/ranger/plugins/ranger_devicons
```

2. Agregar el soporte de iconos en ranger

```
echo "default_linemode devicons" >> $HOME/.config/ranger/rc.conf
```
