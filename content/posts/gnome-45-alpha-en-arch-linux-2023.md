---
title: "Instalar GNOME 45 en Arch Linux con el repositorio FCGU"
date: 2023-09-24T14:44:48-06:00
draft: false
tags: ["arch linux", "gnome", "repositorios", "fcgu"]
categories: ["guias"]
summary: "Cómo agregar el repositorio FCGU en Arch Linux para probar versiones de GNOME que aún no llegan a los repos oficiales."
---
El repositorio **FCGU** (Future GNOME Packages) sirve para probar versiones de GNOME que todavía no llegan a los repos oficiales de Arch Linux. Así lo configuré.

## Agregar la llave

```bash
sudo pacman-key --keyserver hkps://keys.openpgp.org --recv-keys 6E58E886A8E07538A2485FAED6A4F386B4881229

sudo pacman-key --lsign-key 6E58E886A8E07538A2485FAED6A4F386B4881229
```

## Instalar el mirrorlist

```bash
sudo pacman -U https://br-mirror.amanoteam.com/fcgu/fcgu-mirrorlist-4-3-any.pkg.tar.zst
```

## Agregar el repositorio

Editamos `/etc/pacman.conf` y añadimos:

```
[fcgu]
Include = /etc/pacman.d/fcgu-mirrorlist
```

*Nota: si quieres regresar a la versión anterior, solo elimina las líneas del paso anterior.*

Fuente: [github.com/fabiscafe/fcgu](https://github.com/fabiscafe/fcgu)

*Actualizado (2026): GNOME 45 ya es una versión antigua; el repositorio FCGU sigue existiendo para probar versiones más recientes de GNOME. Tanto la llave como el paquete `fcgu-mirrorlist` pueden haber cambiado, así que revisa el repositorio antes de ejecutar los comandos.*

![Instalar GNOME 45 en Arch Linux con el repositorio FCGU](/images/telegram/photo_229@24-09-2023_14-44-48.jpg)
