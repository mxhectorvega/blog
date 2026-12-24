---
title: "Drivers de WiFi Broadcom en una MacBook con Arch"
date: 2022-04-25T20:37:20-06:00
draft: false
tags: ["arch", "linux", "macbook", "wifi", "broadcom"]
categories: ["guias"]
summary: "Cómo dejar funcionando el WiFi (y de paso el bluetooth y la webcam) en una MacBook con Arch puro, bloqueando los módulos viejos e instalando el driver de Broadcom."
---
Si tienes una MacBook con Arch puro y duro, lo primero es saber con qué tarjeta de red estás lidiando. Casi siempre es una Broadcom, así que empieza por identificarla:

## Identifica tu tarjeta

```bash
lspci | grep Network
```

## Bloquea los módulos que estorban

Crea el archivo de configuración y ábrelo con tu editor:

```bash
sudo touch /etc/modprobe.d/broadcom-wl-dkms.conf

sudo nano /etc/modprobe.d/broadcom-wl-dkms.conf
```

Dentro del archivo agrega estas líneas, que evitan que el kernel cargue los drivers antiguos:

```bash
blacklist b43
blacklist b43legacy
blacklist bcm43xx
blacklist bcma
blacklist brcm80211
blacklist brcmfmac
blacklist brcmsmac
blacklist ssb
```

## Instala el driver y regenera el initramfs

```bash
sudo pacman -Syu linux-headers broadcom-wl-dkms

sudo mkinitcpio -p linux
```

Reinicia la máquina y disfruta del WiFi en tu MacBook.

**Nota 1:** El bluetooth lo toma por defecto, ya que va en la misma placa WiFi.

**Nota 2:** La webcam de la MacBook necesita el paquete AUR `facetimehd-firmware` para funcionar bien.

![Drivers de WiFi Broadcom en una MacBook con Arch](/images/telegram/photo_148@25-04-2022_20-37-20.jpg)
