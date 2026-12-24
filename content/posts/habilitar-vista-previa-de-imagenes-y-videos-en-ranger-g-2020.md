---
title: "Vista previa de imágenes y vídeos en ranger"
date: 2020-10-06T13:24:19-06:00
draft: false
tags: ["ranger", "terminal", "arch linux", "ueberzug"]
categories: ["guias"]
summary: "Cómo activar las miniaturas de imágenes y vídeos en ranger con ffmpegthumbnailer y ueberzugpp."
---
ranger es de esos programas que no sueltas una vez que te acostumbras. Lo único que le falta de fábrica son las miniaturas, pero se arreglan en tres pasos.

## 1. Instala las dependencias

```bash
sudo pacman -S ffmpegthumbnailer ueberzugpp
```

`ffmpegthumbnailer` genera las miniaturas de vídeo y `ueberzugpp` se encarga de dibujar las imágenes dentro de la terminal. Si tu distro no lo tiene en los repos oficiales, búscalo en el AUR.

## 2. Activa las imágenes en ranger

Edita `~/.config/ranger/rc.conf` y busca la línea:

```bash
set preview_images false
```

Cámbiala por:

```bash
set preview_images true
```

Si aun así no ves nada, agrega también:

```bash
set preview_images_method ueberzug
```

## 3. Habilita vídeo y audio en scope.sh

Edita `~/.config/ranger/scope.sh` y busca la sección "Video and audio". Descomenta estas líneas:

```bash
video/* | audio/*)
  mediainfo "${FILE_PATH}" && exit 5
  exiftool "${FILE_PATH}" && exit 5
  exit 1;;
```

Con eso ya tienes vista previa de imágenes y vídeos sin salir de la terminal.

*Actualizado (2026): el paquete original `ueberzug` ya no tiene mantenimiento; usa `ueberzugpp`, un reemplazo mantenido que expone el mismo comando `ueberzug`, así que ranger lo aprovecha sin cambios. También conviene revisar que `preview_images_method` esté en `ueberzug`.*
