---
title: "Habilitar vista previa de imágenes y vídeos en ranger (getor de archivos en terminal st)."
date: 2020-10-06T13:24:19-06:00
draft: true
tags: ["arch", "terminal", "audio", "video"]
categories: ["guias"]
summary: "HABILITAR VISTA PREVIA DE IMÁGENES Y VÍDEOS EN RANGER (GETOR DE ARCHIVOS EN TERMINAL ST). 1. instalar los paquetes…"
---
1. instalar los paquetes ffmpegthumbnailer y ueberzug

2. Editar el archivo .config/ranger/rc.config ;  busque la linea que contenga el texto "set preview_images false" cambiando por:
`set preview_images true`

3. Editar el archivo .config/ranger/[scope.sh](scope.sh) ; busque la linea que contenga el texto "Video and audio" descomentando las siguientes lineas

```
video/* | audio/*)
  mediainfo "${FILE_PATH}" && exit 5
  exiftool "${FILE_PATH}" && exit 5
  exit 1;;
```
