---
title: "Instalar drivers broadcom WIFI MacBook pro 2011 (bcm5974) en openSUSE aeon"
date: 2024-08-19T22:36:11-06:00
draft: true
tags: ["terminal", "macos"]
categories: ["guias"]
summary: "INSTALAR DRIVERS BROADCOM WIFI MACBOOK PRO 2011 (BCM5974) EN OPENSUSE AEON shell sudo transactional-update shell…"
---
```shell
sudo transactional-update shell
```

```shell
sudo zypper ar -cfp 90 'https://ftp.gwdg.de/pub/linux/misc/packman/suse/openSUSE_Tumbleweed/Essentials/' packman-essentials
```

```shell
sudo zypper in broadcom-wl
```

```shell
exit
```

```shell
sudo transactional-update reboot
```

Fuente: [es.opensuse.org/Repositorios_comunitarios](es.opensuse.org/Repositorios_comunitarios)
