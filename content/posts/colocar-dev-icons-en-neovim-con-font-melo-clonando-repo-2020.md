---
title: "Instalar Nerd Fonts para los dev-icons en Neovim"
date: 2020-10-04T23:26:45-06:00
draft: false
tags: ["neovim", "fuentes", "linux", "terminal"]
categories: ["guias"]
summary: "Cómo dejar listas las Nerd Fonts en el sistema para que Neovim y la terminal muestren bien los iconos."
---
## 1. Crea el directorio de fuentes

bash
mkdir -p ~/.local/share/fonts


## 2. Descarga la fuente

El truco viejo era clonar el repo de nerd-fonts y copiar el `.otf` a mano. Ese archivo ya no existe con ese nombre, así que ahora lo más simple es bajar el paquete desde los releases oficiales:

bash
cd ~/.local/share/fonts && curl -fLo "DroidSansMono.zip" https://github.com/ryanoasis/nerd-fonts/releases/latest/download/DroidSansMono.zip


## 3. Descomprime y refresca la caché de fuentes

bash
unzip DroidSansMono.zip -d DroidSansMono && fc-cache -fv


## 4. Selecciónala en Neovim

En tu configuración de Neovim (o en la terminal) elige la fuente **DroidSansMono Nerd Font**. Con eso los dev-icons se ven correctos.

*Actualizado (2026): el archivo `Droid Sans Mono Nerd Font Complete.otf` del repo ya no existe; Nerd Fonts v3 cambió los nombres de los archivos y ahora se recomienda bajar los paquetes desde la página de releases.*
