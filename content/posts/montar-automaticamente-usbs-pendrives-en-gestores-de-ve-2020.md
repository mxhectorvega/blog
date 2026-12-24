---
title: "Montar automáticamente USBs en gestores de ventanas minimalistas"
date: 2020-12-29T09:54:25-06:00
draft: false
tags: ["arch linux", "devmon", "udevil", "usb", "minimalismo"]
categories: ["guias"]
summary: "Cómo montar pendrives automáticamente en entornos mínimos usando devmon/udevil."
---
Si usas un gestor de ventanas ligero o un entorno mínimo, montar un USB a mano puede ser un fastidio. Una opción es `devmon`, que viene dentro de `udevil`.

## Instalación

En Arch, `devmon` ya no está en los repos oficiales como paquete suelto; instala `udevil` desde AUR con tu helper:

```bash
yay -S udevil
```

O con paru:

```bash
paru -S udevil
```

## Arranque automático

Agrega esto a tu archivo de inicio (por ejemplo, `.xinitrc`, `bspwmrc` o el que uses):

```bash
devmon &
```

Con eso debería detectar y montar los pendrives automáticamente.

*Actualizado (2026): el paquete `devmon` ya no se instala con `pacman -S devmon`; hoy se usa `udevil`, que lo incluye, desde AUR.*
