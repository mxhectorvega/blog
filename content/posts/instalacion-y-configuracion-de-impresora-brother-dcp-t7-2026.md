---
title: "Instalar una Brother DCP-T730DW por WiFi en Arch Linux"
date: 2026-03-29T01:28:20-06:00
draft: false
tags: ["arch linux", "impresora", "brother", "cups", "wifi"]
categories: ["guias"]
summary: "Pasos para dejar funcionando una impresora Brother DCP-T730DW en Arch Linux usando CUPS, el driver de AUR y conexión por IP."
---
## Paquetes y servicio
```bash
sudo pacman -S cups cups-filters ghostscript
```

```bash
sudo systemctl enable --now cups
```

## Permisos para tu usuario
```bash
sudo usermod -aG lp,sys $(whoami)
```

## Driver
```bash
paru -S brother-dcpt730dw
```

## Agregar la impresora
En la configuración de impresoras de tu escritorio o con `system-config-printer`, elige el controlador que corresponda al modelo. Luego usa la IP de la impresora con esta URI:

```bash
lpd://<IP>/BINARY_P1
```

*Nota: si el paquete `brother-dcpt730dw` no aparece en AUR o cambió de nombre, revisa el estado del paquete antes de instalarlo.*

![Instalar una Brother DCP-T730DW por WiFi en Arch Linux](/images/telegram/photo_265@29-03-2026_01-28-20.jpg)
