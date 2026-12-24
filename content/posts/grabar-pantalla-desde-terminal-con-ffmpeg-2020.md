---
title: "Grabar pantalla desde terminal con FFmpeg"
date: 2020-10-04T23:32:44-06:00
draft: true
tags: ["terminal", "x11", "video"]
categories: ["guias"]
summary: "GRABAR PANTALLA DESDE TERMINAL CON FFMPEG Ejecutar la siguiente linea en terminal reemplazando la resolución según…"
---
Ejecutar la siguiente linea en terminal  reemplazando la resolución según su monitor:

```
ffmpeg -f x11grab -r 30 -s 1920x1080 -i :0 -f pulse -ac 2 -ar 44100 -i default -isync -async 1 -vcodec libx264 -preset faster -crf 20 -acodec libvorbis -ar 44100 -q:a 1 video.mp4
```
