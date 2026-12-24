---
title: "Configurar RetroArch fácil en Arch Linux puro y duro"
date: 2022-02-16T13:48:31-06:00
draft: false
tags: ["arch linux", "retroarch", "emuladores", "libretro"]
categories: ["guias"]
summary: "Instalar RetroArch desde los repos oficiales, ajustar el retroarch.cfg y bajar núcleos desde el actualizador en línea."
---
## Instalar RetroArch

```bash
sudo pacman -S retroarch
```

## Primer arranque

Abre RetroArch una vez desde el menú de aplicaciones y ciérralo. Ese primer arranque es el que crea los directorios y el archivo de configuración genérico en `~/.config/retroarch/`.

## Ajustar el archivo de configuración

Ahora edita `~/.config/retroarch/retroarch.cfg` y busca estas claves para dejarlas así:

```bash
assets_directory = "~/.config/retroarch/assets"
core_updater_show_experimental_cores = "true"
libretro_directory = "~/.config/retroarch/cores"
libretro_info_path = "~/.config/retroarch/cores/info"
menu_show_core_updater = "true"
```

Un truco para no pelearte con el editor:

```bash
sed -i 's|^assets_directory.*|assets_directory = "~/.config/retroarch/assets"|' ~/.config/retroarch/retroarch.cfg
```

## Actualizar desde el propio RetroArch

Vuelve a abrir RetroArch y entra al menú **Actualizador en línea**:

- **Actualizador de recursos** para bajar los assets.
- **Actualizar archivos de información de núcleos** para que aparezcan los cores disponibles.

Con eso ya puedes descargar los núcleos (emuladores) y empezar a jugar tus clásicos.

## Alternativa en Arch

Si prefieres tener los cores como paquetes del sistema, en los repos oficiales hay varios `libretro-*`:

```bash
pacman -Ss libretro
```

*Actualizado (2026): los números de línea del `retroarch.cfg` ya no coinciden con los de 2022, así que mejor busca las claves por nombre. El resto del flujo (actualizador en línea y cores) sigue igual.*

![Configurar RetroArch fácil en Arch Linux puro y duro](/images/telegram/photo_128@16-02-2022_13-48-31.jpg)
