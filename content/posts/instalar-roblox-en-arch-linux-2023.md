---
title: "Instalar roblox en Arch Linux"
date: 2023-04-15T17:08:25-06:00
draft: true
tags: ["arch", "juegos", "git"]
categories: ["guias"]
summary: "INSTALAR ROBLOX EN ARCHLINUX Instalamos wine: sudo pacman -Syu wine gnutls lib32-gnutls libpulse lib32-libpulse…"
---
Instalamos wine:

```
sudo pacman -Syu wine gnutls lib32-gnutls libpulse lib32-libpulse
```

Instalamos grape.juice (roblox launcher:)

```
git clone --depth=1 https://aur.archlinux.org/grapejuice-git.git /tmp/grapejuice-git
cd /tmp/grapejuice-git
makepkg -si
```

**NOTA:** Puede ejecutar roblox con los drivers Vulkan, si hay diferencia en el consumo del CPU y GPU.

**PD.** Puede descargarlo de flatpak y evitar los puntos de instalación de WINE, así como clonar el repo, pero no funcionara con drivers Vulkan (DirectX).

![Instalar roblox en Arch Linux](/images/telegram/photo_215@15-04-2023_17-08-25.jpg)
