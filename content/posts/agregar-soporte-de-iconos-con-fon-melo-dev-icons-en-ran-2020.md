---
title: "Iconos en ranger con ranger_devicons en Arch Linux"
date: 2020-10-05T00:11:38-06:00
draft: false
tags: ["arch linux", "ranger", "terminal", "plugins"]
categories: ["guias"]
summary: "Cómo clonar el plugin ranger_devicons y activar los iconos en ranger con una sola línea en rc.conf."
---
Ranger se ve mucho más agradable cuando muestra iconos junto a cada archivo. Con el plugin **ranger_devicons** esto toma menos de un minuto.

## Clonar el plugin en la carpeta de ranger

```bash
git clone https://github.com/alexanderjeurissen/ranger_devicons ~/.config/ranger/plugins/ranger_devicons
```

## Activar el modo de iconos

Agrega la línea al final de tu `rc.conf`:

```bash
echo "default_linemode devicons" >> $HOME/.config/ranger/rc.conf
```

Con eso, la próxima vez que abras ranger ya verás los iconos en el listado de archivos.
