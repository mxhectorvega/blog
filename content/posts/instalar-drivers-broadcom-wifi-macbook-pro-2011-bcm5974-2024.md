---
title: "Instalar el driver WiFi Broadcom en un MacBook Pro 2011 con openSUSE Aeon"
date: 2024-08-19T22:36:11-06:00
draft: false
tags: ["broadcom", "wifi", "macbook", "aeon", "opensuse"]
categories: ["guias"]
summary: "Cómo instalar broadcom-wl desde Packman en Aeon para que funcione el WiFi de un MacBook Pro de 2011."
---
## Abrir el shell transaccional

Aeon es inmutable, así que los cambios se hacen dentro de un shell de `transactional-update`:

```bash
sudo transactional-update shell
```

## Agregar el repositorio de Packman

El driver `broadcom-wl` no está en los repos oficiales; viene de Packman Essentials:

```bash
sudo zypper ar -cfp 90 'https://ftp.gwdg.de/pub/linux/misc/packman/suse/openSUSE_Tumbleweed/Essentials/' packman-essentials
```

## Instalar el driver

```bash
sudo zypper in broadcom-wl
```

## Salir y reiniciar

```bash
exit
```

```bash
sudo transactional-update reboot
```

Fuente: [es.opensuse.org/Repositorios_comunitarios](https://es.opensuse.org/Repositorios_comunitarios)
