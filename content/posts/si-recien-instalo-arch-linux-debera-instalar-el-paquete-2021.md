---
title: "Instalar el conector de GNOME Shell en Arch Linux"
date: 2021-04-22T21:24:31-06:00
draft: false
tags: ["arch linux", "gnome", "extensiones", "linux"]
categories: ["guias"]
summary: "Si acabas de instalar Arch Linux, este paquete es el que hace que las extensiones de GNOME Shell funcionen bien."
---
## Conector de GNOME Shell en Arch

Si acabas de instalar Arch Linux y quieres que las extensiones de GNOME Shell se integren correctamente con el navegador, necesitas este paquete:

```bash
yay -S gnome-browser-connector
```

Con eso las extensiones funcionan como deben.

*Actualizado (2026): el paquete `chrome-gnome-shell` fue renombrado a `gnome-browser-connector` en 2022. Si prefieres los repos oficiales, está en `extra`: `sudo pacman -S gnome-browser-connector`.*
