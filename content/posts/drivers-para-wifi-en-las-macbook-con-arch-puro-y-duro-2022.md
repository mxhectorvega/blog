---
title: "Drivers para WIFI en las MacBook con Arch puro y duro"
date: 2022-04-25T20:37:20-06:00
draft: true
tags: ["arch", "redes", "macos"]
categories: ["guias"]
summary: "DRIVERS PARA WIFI EN LAS MACBOOK CON ARCH PURO Y DURO Revisa que nombre de tarjeta de red tiene, seguro es una…"
---
Revisa que nombre de tarjeta de red tiene, seguro es una boardcom:

```
lspci | grep Network
```

Habilita el modulo:

```
sudo touch /etc/modprobe.d/broadcom-wl-dkms.conf

sudo nano /etc/modprobe.d/broadcom-wl-dkms.conf
```

Agregue al archivo las siguientes lineas:

```
blacklist b43
blacklist b43legacy
blacklist bcm43xx
blacklist bcma
blacklist brcm80211
blacklist brcmfmac
blacklist brcmsmac
blacklist ssb
```

Luego ejecute:

```
sudo pacman -Syu linux-headers broadcom-wl-dkms

sudo mkinitcpio -p linux
```

Reinicie el ordenador y disfrute de su WIFI en su poderosa MacBook.

**Nota 1:** El bluetooth lo toma por defecto ya que esta en la misma placa WIFI.

**Nota 2:** La webcam de su MacBook requiere del paquete AUR `facetimehd-firmware` para poderla utilizar adecuadamente.

![Drivers para WIFI en las MacBook con Arch puro y duro](/images/telegram/photo_148@25-04-2022_20-37-20.jpg)
