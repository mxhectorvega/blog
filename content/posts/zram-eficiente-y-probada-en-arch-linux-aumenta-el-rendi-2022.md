---
title: "ZRAM eficiente y probada en Arch Linux (aumenta el rendimiento 20% mas)"
date: 2022-01-03T22:40:51-06:00
draft: true
tags: ["arch"]
categories: ["guias"]
summary: "Zram eficiente y probada en ArchLinux (aumenta el rendimiento 20% mas) 1. Instale el paquete sudo pacman -S…"
---
1. Instale el paquete

```
sudo pacman -S zram-generator
```

2. Crea el archivo de config (si no, de todos modos toma una config básica por defecto)

```
sudo nano /etc/systemd/zram-generator.conf
```

3. Copia y pega en la config el siguiente texto donde para tener la mejor eficiencia.

```
[zram0]
zram-size= ram
compression-algorithm = zstd
```
