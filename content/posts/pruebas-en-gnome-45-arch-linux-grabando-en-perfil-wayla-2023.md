---
title: "Pruebas en GNOME 45 Arch Linux grabando en perfil Wayland y Xorg"
date: 2023-10-25T20:23:07-06:00
draft: true
tags: ["arch", "gnome", "wayland", "x11", "virtualizacion"]
categories: ["guias"]
summary: "PRUEBAS EN GNOME 45 ARCHLINUX GRABANDO EN PERFIL WAYLAND Y XORG: Banda les tengo el resultado de unas pruebas que…"
---
*Banda les tengo el resultado de unas pruebas que hice por que estaba algo renuente a migrar a Wayland por que aun hay algunas cosas que no jalan al 100%, pero creo que hoy tome la decisión que mejor me acomodo a mis necesidades.*

🖥 Estacion de trabajo (AMD desktop KIT 4700s):
• CPU AMD Zen2 8 núcleos 16 hilos 3.6GHz
• RAM 16GB DDR5 a 750 MT/s
• GPU Radeon RX550 (2GB)
• SSD 25GB tabla de partición GTP, sistema de archivos brtfs próximo a cambiar a EXT4 gracias al vídeo de @LastDragonMX ).

**❎ PERFIL XORG:**
Grabación con OBS Studio con FFMPEG VAAPI HVEC
Reproduciendo música desde Spotify Electron.
Reproduciendo  1 vídeo a 1080 de youtube en Firefox.
Jugando SuperMarioWonder en emulador YUZU.
Programas abiertos en segundo plano:
Telegram, BlackBox, Servicios QEMU, MissionCenter.

*Resultados: Se corta el vídeo y el audio, por 30 segundos parpadea y otros 30 se congela la imagen, el GPU esa a 100%* 😢

✅ **PERFIL WAYLAND**:
Grabación con OBS Studio con FFMPEG VAAPI HVEC
Reproduciendo música desde Spotify Electron.
Reproduciendo  1 vídeo a 1080 de youtube en Firefox.
Jugando SuperMarioWonder en emulador YUZU.
Programas abiertos en segundo plano:
Telegram, BlackBox, Servicios QEMU, MissionCenter.

*Resultados: El audio y el vídeo es fluido, el gpu esta al 100%*💪🏻
