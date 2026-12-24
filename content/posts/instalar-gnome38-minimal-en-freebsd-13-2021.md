---
title: "Instalar GNOME minimal en FreeBSD sin arrastrar medio sistema"
date: 2021-04-30T03:00:06-06:00
draft: false
tags: ["freebsd", "gnome", "bsd", "guia"]
categories: ["guias"]
summary: "Guía breve para instalar GNOME minimal en FreeBSD: paquetes, rc.conf y fstab, con el consumo de recursos que puedes esperar."
---
## Antes de empezar

Lo más recomendable es hacerlo sobre una instalación limpia del sistema. Con eso listo, instala los paquetes del escritorio:

```bash
doas pkg install gdm xorg gnome-lite
```

## Configurar el arranque

Al terminar la instalación de los paquetes, agrega estas líneas a `/etc/rc.conf`:

```bash
doas nvim /etc/rc.conf

dbus_enable="YES"
moused_enable="YES"
gdm_enable="YES"
gnome_enable="YES"
```

Y en `/etc/fstab`:

```bash
doas nvim /etc/fstab

proc /proc procfs rw 0 0
```

**NOTA:** necesitas tener instalados `doas` y `neovim` de antemano para poder instalar paquetes desde tu usuario.

**PD.** Yo le agregué `gnome-terminal` porque me resulta más cómodo. Esta instalación mínima consume alrededor de 1 GB, aunque en los BSD 1 GB se siente como si fueran 350 MB.

![Instalar GNOME minimal en FreeBSD sin arrastrar medio sistema](/images/telegram/photo_49@30-04-2021_03-00-06.jpg)
