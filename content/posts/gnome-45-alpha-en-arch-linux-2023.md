---
title: "GNOME 45 alpha en Arch Linux"
date: 2023-09-24T14:44:48-06:00
draft: true
tags: ["arch", "gnome", "git"]
categories: ["guias"]
summary: "GNOME 45 ALPHA EN ARCHLINUX Agregamos la llave: sudo pacman-key --keyserver hkps://keys.openpgp.org --recv-keys…"
---
Agregamos la llave:

```
sudo pacman-key --keyserver hkps://keys.openpgp.org --recv-keys 6E58E886A8E07538A2485FAED6A4F386B4881229

sudo pacman-key --lsign-key 6E58E886A8E07538A2485FAED6A4F386B4881229
```

Agregamos el mirrorlist:

```
sudo pacman -U https://br-mirror.amanoteam.com/fcgu/fcgu-mirrorlist-4-3-any.pkg.tar.zst
```

Agregamos el repositorio en /etc/pacman.conf

```
[fcgu]
Include = /etc/pacman.d/fcgu-mirrorlist
```

*Nota: Si quiere regresar a la versión anterior solo elimine las lineas del paso anterior.*

Fuente: [github.com/fabiscafe/fcgu](github.com/fabiscafe/fcgu)

![GNOME 45 alpha en Arch Linux](/images/telegram/photo_229@24-09-2023_14-44-48.jpg)
