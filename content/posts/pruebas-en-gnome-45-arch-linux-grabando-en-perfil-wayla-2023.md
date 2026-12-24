---
title: "Pruebas de GNOME 45 en Arch Linux: Wayland vs. Xorg"
date: 2023-10-25T20:23:07-06:00
draft: false
tags: ["gnome", "arch linux", "wayland", "xorg", "obs studio"]
categories: ["guias"]
summary: "Comparé OBS Studio, Spotify, YouTube, Yuzu y varios programas en segundo plano bajo Xorg y Wayland. Wayland ganó en fluidez para mi equipo."
---
## Contexto
Estaba renuente a migrar a Wayland porque algunas cosas no funcionan al 100%. Hice unas pruebas en mi equipo y hoy tengo más claro qué me conviene.

## Equipo de pruebas
- CPU AMD Zen 2, 8 núcleos/16 hilos a 3.6 GHz
- 16 GB GDDR6 a 750 MT/s (el kit 4700S usa GDDR6, no DDR5)
- GPU Radeon RX550 de 2 GB
- SSD de 25 GB con tabla GPT y Btrfs; pronto lo cambiaré a EXT4, gracias al video de @LastDragonMX

## Perfil Xorg
Grabación con OBS Studio usando FFmpeg VAAPI HEVC.
Reproduciendo música en Spotify Electron.
Un video de YouTube a 1080p en Firefox.
Jugando Super Mario Wonder en el emulador Yuzu.
En segundo plano: Telegram, BlackBox, servicios QEMU y MissionCenter.

**Resultado:** el video y el audio se cortan; hay parpadeos de unos 30 segundos y luego la imagen se congela otros 30. La GPU se va al 100%. 😢

## Perfil Wayland
Misma configuración: OBS Studio con FFmpeg VAAPI HEVC, Spotify Electron, video de YouTube a 1080p en Firefox, Super Mario Wonder en Yuzu y los mismos programas en segundo plano.

**Resultado:** audio y video fluidos, con la GPU al 100%. 💪🏻

## Conclusión
Para mi uso, Wayland se comportó mejor en esta prueba. No digo que sea perfecto para todos, pero a mí me acomoda más.

*Actualizado (2026): GNOME 45 ya es una versión antigua; en 2026 Wayland es el entorno predeterminado en GNOME y Xorg está en retirada. Yuzu fue descontinuado en 2024 tras acciones legales, así que para pruebas actuales conviene usar alternativas mantenidas o hardware real.*
