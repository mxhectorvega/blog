---
title: "Instalación y configuración de impresora brother dcp t730dw (WIFI) en Arch Linux"
date: 2026-03-29T01:28:20-06:00
draft: true
tags: ["arch", "terminal", "impresora"]
categories: ["guias"]
summary: "INSTALACIÓN Y CONFIGURACIÓN DE IMPRESORA BROTHER DCP T730DW (WIFI) EN ARCHLINUX: - Instalar los paquetes necesarios…"
---
- Instalar los paquetes necesarios e iniciar los servicios de impresión:

```shell
sudo pacman -S cups cups-filters ghostscript
```

```shell
sudo systemctl enable --now cups
```

- Agregar los permisos de impresión a tu usuario:

```shell
sudo usermod -aG lp,sys $(whoami)
```

- Instalar los drivers:

```
paru -S brother-dcpt730dw
```

- Agregar la impresora seleccionado el controlador manualmente que corresponde a la impresora.

- Agregarla con la dirección IP en configuración de impresoras de tu entorno de escritorio o con la herramienta system-config-printer.

```
lpd://<IP>/BINARY_P1
```

![Instalación y configuración de impresora brother dcp t730dw (WIFI) en Arch Linux](/images/telegram/photo_265@29-03-2026_01-28-20.jpg)
