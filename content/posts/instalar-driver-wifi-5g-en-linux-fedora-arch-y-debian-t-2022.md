---
title: "Instalar driver WIFI 5g en Linux Fedora, Arch y Debian (tp-link ac600 wireless realtek"
date: 2022-09-04T20:21:39-06:00
draft: true
tags: ["arch", "fedora", "debian", "git"]
categories: ["guias"]
summary: "INSTALAR DRIVER WIFI 5G EN LINUX FEDORA, ARCH Y DEBIAN (TP-Link AC600 wireless Realtek RTL8811AU Archer T2U Nano)…"
---
Archlinux:**

```
sudo pacman -Syu --needed base-devel git dkms linux-headers

git clone https://aur.archlinux.org/rtl88xxau-aircrack-dkms-git.git

cd rtl88xxau-aircrack-dkms-git

makepkg -si
```

O solo instale el paquete `rtl88xxau-aircrack-dkms-git` desde yay o paru.

**Fedora, derivadas o clonicas RHEL:**

```
sudo dnf install dkms kernel-devel make

git clone -b v5.6.4.2 https://github.com/aircrack-ng/rtl8812au.git

cd rtl8812au

sudo make dkms_install
```

**Fuente:** [blog.abysm.org/2020/03/realtek-802-11ac-usb-wi-fi-linux-driver-installation](blog.abysm.org/2020/03/realtek-802-11ac-usb-wi-fi-linux-driver-installation)

![Instalar driver WIFI 5g en Linux Fedora, Arch y Debian (tp-link ac600 wireless realtek](/images/telegram/photo_186@04-09-2022_20-21-39.jpg)
