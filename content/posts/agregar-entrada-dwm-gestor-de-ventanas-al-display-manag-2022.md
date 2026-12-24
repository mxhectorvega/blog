---
title: "Cómo agregar dwm al display manager en Arch Linux"
date: 2022-01-07T01:23:57-06:00
draft: false
tags: ["arch linux", "dwm", "display manager", "xsessions", "gestor de ventanas"]
categories: ["guias"]
summary: "Crear la entrada .desktop de dwm en /usr/share/xsessions para que aparezca en la pantalla de inicio de sesión."
---
## El problema

Cuando instalas dwm compilándolo desde el código fuente, el display manager no lo ve: simplemente no aparece en la lista de sesiones disponibles. La solución es dejarle un archivo `.desktop` en `/usr/share/xsessions`.

## Crear la entrada

```bash
sudo mkdir /usr/share/xsessions
sudo nano /usr/share/xsessions/dwm.desktop
```

Y dentro pegas esto:

```ini
[Desktop Entry]
Encoding=UTF-8
Name=Dwm
Comment=Dynamic window manager
Exec=dwm
Icon=dwm
Type=XSession
```

Guarda, cierra el editor y reinicia la sesión. Ya debería aparecer «Dwm» en la pantalla de inicio.
