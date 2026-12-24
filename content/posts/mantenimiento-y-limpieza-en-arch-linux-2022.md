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
