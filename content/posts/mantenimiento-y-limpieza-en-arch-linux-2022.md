---
title: "Mantenimiento y limpieza en Arch Linux"
date: 2022-01-17T08:03:19-06:00
draft: false
tags: ["arch linux", "mantenimiento", "limpieza", "pacman", "systemd"]
categories: ["guias"]
summary: "Rutina de mantenimiento para Arch: refrescar mirrors, actualizar, limpiar cachés de pacman y yay, quitar huérfanos y revisar servicios de systemd."
---
## Actualizar la lista de mirrors

```bash
sudo reflector --verbose --latest 10 --protocol https --sort rate --save /etc/pacman.d/mirrorlist
```

## Actualizar el sistema

```bash
sudo pacman -Syu ; yay -Syu
```

## Eliminar la caché de descargas de programas

```bash
du -sh /var/cache/pacman/pkg/
du -sh ~/.cache/yay
sudo pacman -Scc
yay -Scc
```

## Eliminar paquetes huérfanos

```bash
sudo pacman -Rns $(pacman -Qdtq)
```

## Limpiar la caché de usuario

```bash
du -sh ~/.cache
rm -rf ~/.cache/*
```

## Revisar configuraciones (con cuidado)

```bash
du -sh ~/.config
```

## Revisar servicios de systemd

```bash
systemctl --failed
sudo journalctl -p 3 -xb
```

## Eliminar el registro del journal

```bash
du -sh /var/log/journal
sudo rm -rf /var/log/journal/*
```

## Opcional: BleachBit

```bash
sudo pacman -S bleachbit
```

*Actualizado (2026): `yay -Syu` ya actualiza también los paquetes oficiales, así que el `sudo pacman -Syu` previo es redundante (no hace daño, pero sobra). Para el journal conviene más `sudo journalctl --vacuum-time=2weeks` o `--vacuum-size=200M` que borrar la carpeta a mano. Y si no tienes huérfanos, `pacman -Rns $(pacman -Qdtq)` truena con un error; mejor usa `pacman -Qdtq | sudo pacman -Rns -`.*

## Almacenamiento y TRIM (lo que aprendí después)

A esta rutina le faltaba la parte que sí noto en discos SSD: **TRIM**. En sistemas con ext4 se resuelve con `fstrim.timer`:

```bash
systemctl enable --now fstrim.timer
systemctl list-timers fstrim.timer
```

`fstrim` corre semanalmente y le dice al SSD qué bloques están libres. En los nodos Proxmox quedó activado en los cuatro hosts para el SSD del sistema.

Cuidado con copiar recetas: **en ZFS no existe la opción `discard`** como en ext4. Para un pool ZFS hay dos caminos, `autotrim=on` o `zpool trim <pool>` (manual/programado), y el cron de `zfsutils-linux` solo hace trim por su cuenta a pools **exclusivamente NVMe**. En mis pools (espejos de discos duros de 8 TB y 1 TB) no hay nada que recortar, y ahí `autotrim` está apagado a propósito.

Y para la memoria: si usas zram (`swappiness=150` es correcto ahí) no esperes que `fstrim` tenga nada que ver. Son cosas distintas.

*Actualizado (2026): agregada la parte de TRIM/fstrim y la salvedad de ZFS; en el homelab quedó `fstrim.timer` activo y los pools ZFS sin `autotrim` por ser HDD.*
