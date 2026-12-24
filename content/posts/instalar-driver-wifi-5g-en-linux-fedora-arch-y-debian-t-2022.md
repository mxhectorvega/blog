---
title: "Instalar driver WiFi 5G en Linux: Fedora, Arch y Debian (TP-Link AC600 Realtek)"
date: 2022-09-04T20:21:39-06:00
draft: false
tags: ["linux", "wifi", "drivers", "fedora", "arch"]
categories: ["guias"]
summary: "Guía para compilar el driver Realtek de un adaptador TP-Link AC600 en Arch, Fedora y derivadas RHEL, con nota sobre soporte nativo en kernels modernos."
---
Si tienes un adaptador WiFi USB TP-Link AC600 con chip Realtek y no te lo reconoce Linux, aquí van los pasos que usé para compilar el driver en Arch, Fedora y derivadas de RHEL. Ojo: en 2026 conviene revisar primero si el kernel ya trae soporte nativo (rtw88/rtw89) para tu chip; si es así, no necesitas hacer nada de esto.

## Arch Linux

```bash
sudo pacman -Syu --needed base-devel git dkms linux-headers

git clone https://aur.archlinux.org/rtl88xxau-aircrack-dkms-git.git

cd rtl88xxau-aircrack-dkms-git

makepkg -si
```

O simplemente instala el paquete `rtl88xxau-aircrack-dkms-git` desde yay o paru.

## Fedora, derivadas o clones de RHEL

```bash
sudo dnf install dkms kernel-devel make

git clone -b v5.6.4.2 https://github.com/aircrack-ng/rtl8812au.git

cd rtl8812au

sudo make dkms_install
```

## Fuente

[blog.abysm.org/2020/03/realtek-802-11ac-usb-wi-fi-linux-driver-installation](blog.abysm.org/2020/03/realtek-802-11ac-usb-wi-fi-linux-driver-installation)

*Actualizado (2026): Antes de compilar, revisa si tu kernel ya incluye el módulo rtw88/rtw89 para tu chip Realtek; en muchos casos el adaptador funciona sin drivers externos. Si no, los pasos siguen siendo una alternativa, pero verifica que los repos sigan mantenidos.*

![Instalar driver WiFi 5G en Linux: Fedora, Arch y Debian (TP-Link AC600 Realtek)](/images/telegram/photo_186@04-09-2022_20-21-39.jpg)
