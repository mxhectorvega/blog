---
title: "Cómo hacer que OBS funcione en Wayland sobre Arch Linux"
date: 2022-02-21T23:54:20-06:00
draft: false
tags: ["arch linux", "wayland", "obs", "qt"]
categories: ["guias"]
summary: "Los dos paquetes que arreglan OBS cuando abre en negro o no captura la pantalla bajo Wayland: el plugin de Qt y el portal de escritorio correcto."
---
## Qué pasa cuando OBS no arranca en Wayland

Si usas Wayland y OBS te abre con la ventana en negro, no detecta la captura de pantalla o se cierra al empezar a grabar, el problema casi siempre está en dos cosas: el plugin de Qt para Wayland y el portal de escritorio. En Arch se arregla instalando un par de paquetes.

## Soporte de Qt para Wayland

```bash
sudo pacman -S qt6-wayland --noconfirm
```

## El portal de tu escritorio

Aquí solo necesitas el que corresponde a tu entorno o compositor. Si instalas todos no pasa nada grave, pero es más limpio poner el tuyo:

```bash
# wlroots (Sway, Hyprland, River...)
sudo pacman -S xdg-desktop-portal-wlr --noconfirm

# GNOME
sudo pacman -S xdg-desktop-portal-gnome --noconfirm

# KDE Plasma
sudo pacman -S xdg-desktop-portal-kde --noconfirm

# GTK, como respaldo
sudo pacman -S xdg-desktop-portal-gtk --noconfirm
```

El paquete `xdg-desktop-portal` base entra solo como dependencia, pero si te da problemas puedes forzarlo:

```bash
sudo pacman -S xdg-desktop-portal --noconfirm
```

## Un detalle en wlroots

En compositores basados en wlroots el portal no arranca solo: hay que lanzarlo desde la configuración del compositor (por ejemplo con `exec` en Sway o `exec-once` en Hyprland). Después de instalarlo, cierra sesión y vuelve a entrar para que Wayland lo tome en cuenta.

*Actualizado (2026): OBS ya usa Qt6, así que el paquete que necesitas hoy es `qt6-wayland`. `qt5-wayland` solo hace falta si sigues con una versión antigua de OBS.*
