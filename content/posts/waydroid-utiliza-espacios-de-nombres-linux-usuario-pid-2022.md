---
title: "Waydroid: Android en un contenedor sobre Linux"
date: 2022-03-11T18:47:17-06:00
draft: false
tags: ["waydroid", "android", "wayland", "contenedores"]
categories: ["guias"]
summary: "Waydroid corre Android en un contenedor usando los namespaces de Linux, sin máquina virtual. Enlace a la guía oficial de instalación."
---
Waydroid mete Android en un contenedor usando los espacios de nombres (namespaces) de Linux —usuario, pid, uts, net, mount e ipc— en lugar de una máquina virtual completa. Eso lo hace mucho más ligero que un emulador tradicional y, sobre todo, bastante más rápido.

La guía oficial de instalación está aquí:

[https://waydro.id/#install](https://waydro.id/#install)

Antes de lanzarte, ten en cuenta dos cosas: necesitas una sesión Wayland (no funciona sobre X11) y tu kernel tiene que traer soporte para `binder` (binderfs). En Arch eso suele resolverse con un paquete de módulos DKMS del AUR.

*Actualizado (2026): Waydroid sigue vivo y en Arch se instala desde el AUR. El título original venía cortado a medias, así que lo completé.*

![Waydroid: Android en un contenedor sobre Linux](/images/telegram/photo_131@11-03-2022_18-47-17.jpg)
