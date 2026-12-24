---
title: "Lanzar scrcpy con baja latencia para grabar gameplay por USB"
date: 2025-03-23T10:46:32-06:00
draft: false
tags: ["scrcpy", "android", "linux", "gameplay", "usb"]
categories: ["guias"]
summary: "Mi comando de scrcpy afinado para grabar gameplay desde el celular por USB, con su alias para dejarlo corriendo en segundo plano."
---
## Grabar la pantalla del celular sin lag

Para grabar gameplay desde el teléfono por USB, `scrcpy` es de lo mejor que hay, pero con la configuración por defecto la latencia se nota. Después de darle vueltas, este es el comando que uso:

```bash
scrcpy --no-control --video-bit-rate 6M --max-size 1024 --render-driver opengl --video-encoder c2.exynos.h264.encoder --audio-buffer 20 --force-adb-forward --max-fps 30
```

Un par de notas sobre las banderas:

- `--no-control` deja el teléfono solo como fuente de video, sin que el teclado o el ratón lo controlen.
- `--max-size 1024` y `--max-fps 30` mantienen el flujo ligero.
- `--audio-buffer 20` reduce el retardo del audio.
- `--video-encoder c2.exynos.h264.encoder` es específico de equipos con chip Exynos. En otro dispositivo conviene listar los encoders disponibles con `scrcpy --list-encoders` y elegir el que corresponda.

## Dejarlo corriendo en segundo plano

Si lo vas a usar seguido, un alias en tu `.bashrc` te ahorra escribir todo cada vez:

```bash
alias celular='nohup scrcpy --no-control --video-bit-rate 6M --max-size 1024 --render-driver opengl --video-encoder c2.exynos.h264.encoder --audio-buffer 20 --force-adb-forward --max-fps 30 > /dev/null 2>&1 &'
```

Así lanzas la captura sin bloquear la terminal y sin que te llene la pantalla de logs.
