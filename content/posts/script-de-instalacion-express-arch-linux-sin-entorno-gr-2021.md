---
title: "Script de instalación express de Arch Linux sin entorno gráfico"
date: 2021-01-07T18:41:32-06:00
draft: false
tags: ["arch linux", "instalación", "script", "xorg", "uefi"]
categories: ["guias"]
summary: "Script personal para instalar Arch Linux en modo UEFI/BIOS con drivers básicos y Xorg, sin entorno gráfico."
---
Este script es una instalación express de Arch Linux sin entorno gráfico. Incluye drivers de wifi, bluetooth, video, audio y servidor X (Xorg).

## Instrucciones

1. Inicia en modo UEFI o BIOS con el LiveUSB de Arch Linux.
2. Configura el teclado con `loadkeys es` (o según tu distribución: `la-latin1`, `es`, `en`).
3. Ejecuta:

```bash
curl https://mxhectorvega.github.io/installarch > installarch ; sh installarch
```

4. Selecciona la unidad donde se instalará, por ejemplo `/dev/sdx`.
5. Ingresa una contraseña para root.
6. Ingresa un nombre de usuario estándar.
7. Ingresa una contraseña para el usuario estándar.
8. Ingresa un nombre para el equipo.
9. Ingresa la localización del idioma, por ejemplo `es_MX.UTF-8` o `es_AR.UTF-8`.

> Nota: revisa que el script siga disponible y compatible con la versión actual de Arch Linux.

![Script de instalación express de Arch Linux sin entorno gráfico](/images/telegram/photo_19@07-01-2021_18-41-32.jpg)
