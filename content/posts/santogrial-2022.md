---
title: "El santo grial de mi setup en Linux"
date: 2022-05-07T13:24:14-06:00
draft: false
tags: ["linux", "btrfs", "pipewire", "wayland", "terminal"]
categories: ["guias"]
summary: "La lista de piezas que recomiendo para armar un Linux ligero y a tu medida: Btrfs con subvolúmenes, PipeWire, ZRAM, kernels LTS/Zen/Xanmod, entornos ligeros, gestores de ventanas y apps de terminal."
---
Esta es la lista de cosas que recomiendo cuando alguien quiere armarse un Linux ligero y a su medida. No es una receta cerrada, es el punto de partida que a mí me funciona.

## Sistema de archivos y memoria

- **Btrfs en discos HDD** con subvolúmenes y compresión.
- **ZRAM nativo**, instalado con el paquete `zram-generator`.

## Audio y vídeo

- **PipeWire** como servidor de audio y vídeo.

## Kernel

- Kernels **LTS**, **Zen** o **Xanmod**. Si eres novato, quédate con el LTS.

## Entornos de escritorio ligeros

- Budgie
- Mate
- XFCE

## Gestores de ventanas

Para Wayland o Xorg:

- Sway
- DWM

## Aplicaciones de terminal

- Vim (editor de texto)
- Ranger (gestor de archivos)

## Aplicaciones que no son nativas del escritorio

- imv (visor de imágenes)
- zathura-pdf-mupdf (visor de PDF)
- mpv (reproductor de audio y vídeo)

La gracia de todo esto es que cada pieza hace una cosa y la hace bien; tú armas el conjunto según lo que necesites.
