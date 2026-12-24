---
title: "Configurar RetroArch fácil en Arch Linux puro y duro."
date: 2022-02-16T13:48:31-06:00
draft: true
tags: ["arch", "juegos"]
categories: ["guias"]
summary: "Configurar retroarch 👾 fácil en ArchLinux puro y duro. ● Instale retro arch desde los repos oficiales pacman: sudo…"
---
● Instale retro arch desde los repos oficiales pacman:

```
sudo pacman -S retroarch
```

● Cliqueamos en el icono del software instalado para que se creen los directorios y archivos de configuración genéricos, ahora cerramos retroarch.

● Reemplace el contenido de las lineas de código **13, 112, 2781 y 2836**  del archivo ~/.config/retroarch/retroarch.cfg

```
assets_directory = "~/.config/retroarch/assets"
core_updater_show_experimental_cores = "true"
libretro_directory = "~/.config/retroarch/cores"
libretro_info_path = "~/.config/retroarch/cores/info"
menu_show_core_updater = "true"
```

● Ahora abrimos de nuevo retroarch y cliqueamos en el menú actualizador en linea / Actualizador de recursos, esperamos el proceso de instalación

● De igual modo actualizar la información de los núcleos cliqueando en Actualizar archivos de información de núcleos

● Vuala ya tenemos disponibles núcleos (emuladores) para poder descargarlo y ejecutarlos para los juegos clásicos de distintas

![Configurar RetroArch fácil en Arch Linux puro y duro.](/images/telegram/photo_128@16-02-2022_13-48-31.jpg)
