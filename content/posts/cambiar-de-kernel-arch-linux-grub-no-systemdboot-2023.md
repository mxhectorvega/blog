---
title: "Cambiar de kernel Arch Linux GRUB (no systemdboot)"
date: 2023-08-26T19:53:56-06:00
draft: true
tags: ["arch"]
categories: ["guias"]
summary: "CAMBIAR DE KERNEL ARCHLINUX GRUB (NO SYSTEMDBOOT) Elimine el kernel anterior: sudo pacman -Rns linux sudo pacman -S…"
---
Elimine el kernel anterior:

```
sudo pacman -Rns linux
sudo pacman -S kmod linux-(kernel) linux-(kernel)-headers
```

Genere la imagen nuevamente:

```
sudo mkinitcpio -p linux-(kernel)
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
