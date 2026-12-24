---
title: "Agregar entrada \"dwm\" (gestor de ventanas) al display manager (pantalla de inicio se"
date: 2022-01-07T01:23:57-06:00
draft: true
tags: ["x11"]
categories: ["guias"]
summary: "Agregar entrada \"DWM\" (Gestor de ventanas) al Display Manager (pantalla de inicio se sesión) sudo mkdir…"
---
```
sudo mkdir /usr/share/xsessions
sudo nano /usr/share/xsessions/dwm.desktop

[Desktop Entry]
Encoding=UTF-8
Name=Dwm
Comment=Dynamic window manager
Exec=dwm
Icon=dwm
Type=XSession
```
