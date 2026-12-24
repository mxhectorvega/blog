---
title: "Instalar Roblox en Arch Linux"
date: 2023-04-15T17:08:25-06:00
draft: false
tags: ["roblox", "arch linux", "wine", "gaming"]
categories: ["guias"]
summary: "Guía para correr Roblox en Arch Linux con Wine y Grapejuice, con nota sobre la alternativa actual vía Flatpak."
---
Para correr Roblox en Arch Linux instalamos Wine y sus dependencias de 32 bits:

```bash
sudo pacman -Syu wine gnutls lib32-gnutls libpulse lib32-libpulse
```

Después instalamos Grapejuice, el launcher de Roblox:

```bash
git clone --depth=1 https://aur.archlinux.org/grapejuice-git.git /tmp/grapejuice-git
cd /tmp/grapejuice-git
makepkg -si
```

**Nota:** puedes ejecutar Roblox con los drivers Vulkan, y se nota la diferencia en el consumo de CPU y GPU.

**PD.** También puedes instalarlo desde Flatpak y ahorrarte los pasos de Wine y clonar el repo, pero no funcionará con drivers Vulkan (DirectX).

*Actualizado (2026): hoy lo más recomendable es Sober, el cliente de Roblox para Linux distribuido como Flatpak (`flatpak install flathub org.vinegarhq.Sober`). Grapejuice sigue existiendo, pero su desarrollo está prácticamente detenido.*

![Instalar Roblox en Arch Linux](/images/telegram/photo_215@15-04-2023_17-08-25.jpg)
