---
title: "Crear lanzador de Kitty terminal en dolphin file manager Arch Linux (menu contextual)."
date: 2023-11-26T14:44:24-06:00
draft: true
tags: ["arch", "terminal", "kde"]
categories: ["guias"]
summary: "CREAR LANZADOR DE KITTY TERMINAL EN DOLPHIN FILE MANAGER ARCHLINUX (MENU CONTEXTUAL). Crear el directorio: mkdir -p…"
---
Crear el directorio:

```
mkdir -p $HOME/.local/share/kservices5/ServiceMenus
```

Crear un archivo:

```
nano $HOME/.local/share/kservices5/ServiceMenus/openKittyHere.desktop
```

Que contenga:

```
[Desktop Entry]
Type=Service
ServiceTypes=KonqPopupMenu/Plugin
MimeType=inode/directory;
Actions=openKittyHere;
X-KDE-Priority=TopLevel

[Desktop Action openKittyHere]
TryExec=kitty
Exec=kitty %f
Name=Open Kitty Here
Icon=utilities-terminal
Comment=Opens a terminal at the current folder
```
