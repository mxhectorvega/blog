---
title: "Solución a OBS Wayland en Arch Linux"
date: 2022-02-21T23:54:20-06:00
draft: true
tags: ["arch", "gnome", "kde", "wayland", "video"]
categories: ["guias"]
summary: "Solución a OBS Wayland en ArchLinux instalar el paquete de compatibilidad QT5 sudo pacman -S qt5-wayland --noconfirm…"
---
instalar el paquete de compatibilidad QT5

```
sudo pacman -S qt5-wayland --noconfirm
```

Asi como el paquete correspondiente al DE o WM.

```
sudo pacman -S xdg-desktop-portal-{wlr,gtk,gnome,kde} --noconfirm
```
