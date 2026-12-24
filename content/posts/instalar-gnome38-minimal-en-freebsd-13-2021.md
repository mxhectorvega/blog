---
title: "Instalar gnome38 minimal en FreeBSD 13"
date: 2021-04-30T03:00:06-06:00
draft: true
tags: ["arch", "freebsd", "terminal", "gnome", "x11"]
categories: ["guias"]
summary: "INSTALAR GNOME38 MINIMAL EN FREEBSD 13 ● Preferentemente en una instalación nueva del sistema, instalar los…"
---
● Preferentemente en una instalación nueva del sistema, instalar los siguientes paquetes:

```
doas pkg install gdm xorg gnome3-lite
```

● Al termino de la instalación de los paquetes anteriores , deberá de agregar las siguientes lineas al archivo /etc/rc.conf

```
doas nvim /etc/rc.conf

dbus_enable="YES"
hald_enable="YES"
moused_enable="YES"
gdm_enable="YES"
gnome_enable="YES"
```

● Asi mismo al archivo /etc/fstab

```
doas nvim /etc/fstab

proc /proc procfs rw 0 0
```

**NOTA:** Debe tener previamente instalado doas y neovim para poder instalar paquetes desde su usuario.

**PD.** Personalmente instale gnome-terminal para estar mas cómodo. Esta instalación mínima consume 1GB, aunque para los BSD 1GB es como si fuese 350MB.

![Instalar gnome38 minimal en FreeBSD 13](/images/telegram/photo_49@30-04-2021_03-00-06.jpg)
