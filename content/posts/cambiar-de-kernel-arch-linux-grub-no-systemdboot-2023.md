---
title: "Cambiar de kernel en Arch Linux usando GRUB"
date: 2023-08-26T19:53:56-06:00
draft: false
tags: ["arch linux", "kernel", "grub"]
categories: ["guias"]
summary: "Cómo cambiar de kernel en Arch con GRUB: quitar el viejo, instalar el nuevo con sus headers y regenerar initramfs y grub.cfg."
---
## Antes de empezar

Cuando quiero cambiar de kernel en Arch lo hago con GRUB, porque no uso systemd-boot. El orden importa: primero elimino el kernel viejo y después instalo el nuevo junto con sus headers.

```bash
sudo pacman -Rns linux
sudo pacman -S kmod linux-(kernel) linux-(kernel)-headers
```

Sustituye `(kernel)` por el que quieras usar, por ejemplo `linux-lts` o `linux-zen`.

## Regenerar la imagen y el menú de GRUB

Al terminar hay que reconstruir el initramfs del kernel nuevo y volver a generar la configuración de GRUB:

```bash
sudo mkinitcpio -p linux-(kernel)
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

Con eso el arranque ya debería detectar el kernel nuevo sin problemas.
