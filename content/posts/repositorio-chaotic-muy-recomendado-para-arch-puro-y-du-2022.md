---
title: "Repositorio chaotic muy recomendado para Arch puro y duro"
date: 2022-03-23T20:57:02-06:00
draft: true
tags: ["arch", "debian"]
categories: ["guias"]
summary: "REPOSITORIO CHAOTIC MUY RECOMENDADO PARA ARCH PURO Y DURO 1. Primero, instale la clave principal; luego se puede…"
---
1. Primero, instale la clave principal; luego se puede usar para instalar nuestro conjunto de claves y la lista de espejos.

```
sudo pacman-key --recv-key FBA220DFC880C036 --keyserver keyserver.ubuntu.com
sudo pacman-key --lsign-key FBA220DFC880C036
sudo pacman -U 'https://cdn-mirror.chaotic.cx/chaotic-aur/chaotic-keyring.pkg.tar.zst' 'https://cdn-mirror.chaotic.cx/chaotic-aur/chaotic-mirrorlist.pkg.tar.zst'
```

2. Agregar (agregar al final del archivo) /etc/pacman.conf

```
[chaotic-aur]
Include = /etc/pacman.d/chaotic-mirrorlist
```

Fuente: [aur.chaotic.cx](aur.chaotic.cx)

![Repositorio chaotic muy recomendado para Arch puro y duro](/images/telegram/photo_135@23-03-2022_20-57-02.jpg)
