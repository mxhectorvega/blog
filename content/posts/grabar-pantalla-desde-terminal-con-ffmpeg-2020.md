---
title: "Grabar la pantalla desde la terminal con FFmpeg"
date: 2020-10-04T23:32:44-06:00
draft: false
tags: ["ffmpeg", "linux", "terminal", "captura de pantalla"]
categories: ["guias"]
summary: "Comando de FFmpeg para capturar pantalla y audio en X11, con notas para Wayland y códecs."
---
## Comando base (X11)

bash
ffmpeg -f x11grab -r 30 -s 1920x1080 -i :0 -f pulse -ac 2 -ar 44100 -i default -isync -async 1 -vcodec libx264 -preset faster -crf 20 -acodec libvorbis -ar 44100 -q:a 1 video.mp4


Ajusta `1920x1080` a la resolución de tu monitor.

## Cosas a tener en cuenta

- `x11grab` solo funciona en X11. En Wayland no captura nada; usa `-f pipewire` o herramientas como wf-recorder.
- Meter audio Vorbis dentro de un `.mp4` no es un contenedor estándar. Si tienes problemas, cambia la salida a `.mkv` o usa `-acodec aac`.

*Actualizado (2026): en sesiones Wayland `x11grab` no captura; usa `-f pipewire` o wf-recorder. Además, Vorbis dentro de MP4 no es un contenedor estándar.*
