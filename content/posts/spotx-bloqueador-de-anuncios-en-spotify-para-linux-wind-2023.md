---
title: "SpotX: bloqueador de anuncios en Spotify para Linux, Windows y macOS"
date: 2023-01-18T11:30:08-06:00
draft: false
tags: ["spotify", "spotx", "archlinux", "linux", "opensource"]
categories: ["guias"]
summary: "Cómo instalar SpotX, el parche open source que quita los anuncios de Spotify, con el ejemplo de instalación en Arch Linux."
---
SpotX es un parche open source que elimina los anuncios de Spotify en Linux, Windows y macOS. Como el código está a la vista, puedes revisar qué hace antes de ejecutar nada.

## Instalación en Arch Linux

Primero el cliente oficial desde los repos:

```bash
sudo pacman -S spotify
```

Y luego el script de SpotX:

```bash
bash <(curl -sSL https://raw.githubusercontent.com/SpotX-CLI/SpotX-Linux/main/install.sh)
```

**Nota:** es open source, así que puedes revisar el código fuente para ver qué hace detrás de la ejecución automatizada. Aun así, la regla de siempre: no corras scripts de internet sin echarles un ojo.

**Fuente:** [github.com/SpotX-CLI](github.com/SpotX-CLI)

![SpotX: bloqueador de anuncios en Spotify para Linux, Windows y macOS](/images/telegram/photo_206@18-01-2023_11-30-08.jpg)
