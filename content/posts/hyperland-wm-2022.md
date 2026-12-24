---
title: "Dependencias de Hyprland"
date: 2022-05-15T15:43:07-06:00
draft: false
tags: ["hyprland", "wayland", "arch linux", "dependencias"]
categories: ["guias"]
summary: "Lista de dependencias que necesitaba Hyprland en 2022, con alternativas de paquetes en Arch Linux."
---
## Dependencias de Hyprland

Esta era la lista de dependencias para Hyprland en 2022. La dejo tal cual, con las alternativas que aparecían en Arch Linux:

- cairo (cairo-git, cairo-minimal, cairo-glesv2-bin, cairo-glesv3-bin, cairo-ubuntu)
- libx11 (libx11-git)
- libxcb (libxcb-git)
- libxcomposite
- libxfixes
- libxrender
- pango (pango-ubuntu, pango-minimal-git, pango-git)
- pixman (pixman-git)
- wayland-protocols (wayland-protocols-git)
- wlroots-git (wlroots-strace-git, wlroots-nosystemd-strace-git, wlroots-nosystemd-git, wlroots-nosystemd-minimal-git, wlroots-nosystemd-nox11-git, wlroots-nox11-git, wlroots-no-axrgb-assert-git, wlroots-asan-git, wlroots-eglstreams-git, wayfire-git)
- xcb-proto (xcb-proto-git)
- xcb-util
- xcb-util-keysyms
- xorg-xinput (xorg-xinput-git)
- cmake (cmake-git) (make)
- gcc (fastgcc, gccrs-git, gcc-multilib-git, gcc-git) (make)
- gdb (gdb-git) (make)
- git (git-git, git-vfs, git-run-command-patch-git) (make)
- ninja (ninja-git, ninja-samurai, ninja-mem, ninja-kitware, ninja-bin) (make)

*Actualizado (2026): Hyprland ha cambiado mucho desde 2022. Ya no usa wlroots-git; ahora se apoya en Aquamarine y otras dependencias actuales. Consulta la wiki oficial de Hyprland para la lista vigente.*

![Dependencias de Hyprland](/images/telegram/photo_157@15-05-2022_15-43-07.jpg)
