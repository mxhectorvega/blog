---
title: "Instalar YAY en Arch Linux"
date: 2020-12-21T22:57:19-06:00
draft: false
tags: ["arch linux", "yay", "aur", "helper"]
categories: ["guias"]
summary: "Comando rápido para instalar el helper de AUR YAY en Arch Linux."
---
Si quieres instalar YAY, el helper de AUR, puedes hacerlo con este comando:

```bash
git clone https://aur.archlinux.org/yay.git ; cd yay ; makepkg -si ; cd ~ ; rm -rf yay
```

Recuerda que `makepkg` no debe ejecutarse como root y necesitas tener `base-devel` y `git` instalados.
