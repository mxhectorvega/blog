---
title: "Lanzar scrcpy con baja latencia (grabar game play con dispositivos por USB)"
date: 2025-03-23T10:46:32-06:00
draft: true
tags: ["terminal", "audio", "video", "android"]
categories: ["guias"]
summary: "LANZAR SCRCPY CON BAJA LATENCIA (GRABAR GAME PLAY CON DISPOSITIVOS POR USB) shell scrcpy --no-control…"
---
```shell
scrcpy --no-control --video-bit-rate 6M --max-size 1024 --render-driver opengl --video-encoder c2.exynos.h264.encoder --audio-buffer 20 --force-adb-forward --max-fps 30
```

Si quieres ejecutarlo en segundo plano creando un alias en tu `.bashrc` para facilitar las cosas:

```shell
alias celular='nohup scrcpy --no-control --video-bit-rate 6M --max-size 1024 --render-driver opengl --video-encoder c2.exynos.h264.encoder --audio-buffer 20 --force-adb-forward --max-fps 30 > /dev/null 2>&1 &'
```
