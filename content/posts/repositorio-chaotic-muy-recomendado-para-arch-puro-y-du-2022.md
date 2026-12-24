---
title: "El repositorio Chaotic AUR para Arch Linux puro y duro"
date: 2022-03-23T20:57:02-06:00
draft: false
tags: ["arch linux", "chaotic aur", "pacman", "repositorios"]
categories: ["guias"]
summary: "Cómo añadir el repositorio binario Chaotic AUR a Arch Linux para instalar paquetes de AUR sin compilarlos a mano."
---
Si te gusta mantener Arch Linux lo más puro posible pero no quieres compilar cada paquete de AUR a mano, Chaotic AUR es una de las mejores opciones. Es un repositorio binario que te ahorra tiempo y dolores de cabeza.

## Instalar la clave y los paquetes base

Primero hay que recibir la clave principal del repositorio. Con ella podrás instalar el keyring y la lista de espejos que usa Chaotic.

```bash
sudo pacman-key --recv-key FBA220DFC880C036 --keyserver keyserver.ubuntu.com
sudo pacman-key --lsign-key FBA220DFC880C036
sudo pacman -U 'https://cdn-mirror.chaotic.cx/chaotic-aur/chaotic-keyring.pkg.tar.zst' 'https://cdn-mirror.chaotic.cx/chaotic-aur/chaotic-mirrorlist.pkg.tar.zst'
```

## Añadir el repositorio a pacman

Ahora agrega estas líneas al final de `/etc/pacman.conf`:

```bash
[chaotic-aur]
Include = /etc/pacman.d/chaotic-mirrorlist
```

Después solo queda sincronizar los repositorios con `sudo pacman -Syu` y ya podrás instalar paquetes de Chaotic como cualquier otro.

Fuente: [aur.chaotic.cx](https://aur.chaotic.cx)

![El repositorio Chaotic AUR para Arch Linux puro y duro](/images/telegram/photo_135@23-03-2022_20-57-02.jpg)
