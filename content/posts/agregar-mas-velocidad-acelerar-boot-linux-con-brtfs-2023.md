---
title: "Acelerar el arranque en Btrfs con opciones de montaje"
date: 2023-08-26T19:57:49-06:00
draft: false
tags: ["btrfs", "linux", "rendimiento"]
categories: ["guias"]
summary: "Ajuste rápido del fstab en Btrfs: cambiar relatime por noatime y compress=zstd:1 en todas las particiones menos /boot."
---
## Por qué tocar el fstab

En Btrfs las opciones de montaje pueden darte un arranque más ágil y menos escrituras innecesarias. El archivo a editar es:

```bash
sudo nano /etc/fstab
```

## Qué reemplazar

En todas las particiones con formato Btrfs, excepto la de `/boot`, cambia `relatime` por:

```
noatime,compress=zstd:1
```

`noatime` evita que se registre la hora de acceso en cada lectura, y `compress=zstd:1` comprime con zstd en nivel 1, que es rápido y da buen ratio.
