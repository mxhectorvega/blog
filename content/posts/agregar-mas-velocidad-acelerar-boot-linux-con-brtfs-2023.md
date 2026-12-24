---
title: "Agregar mas velocidad (acelerar boot Linux) con brtfs"
date: 2023-08-26T19:57:49-06:00
draft: true
tags: ["arch"]
categories: ["guias"]
summary: "AGREGAR MAS VELOCIDAD (ACELERAR BOOT LINUX) CON BRTFS Edite el archivo sudo nano /etc/fstab Cambie o reemplace en…"
---
Edite el archivo 

```
sudo nano /etc/fstab
```

Cambie o reemplace en todas las particiones con formato BTRFS, menos (/boot), `relatime` por:

```
noatime,compress=zstd:1
```
