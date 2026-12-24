---
title: "Optimizar ZRAM en Arch Linux: ajustes que sí se notan"
date: 2025-05-10T10:32:26-06:00
draft: false
tags: ["arch linux", "zram", "rendimiento", "swap"]
categories: ["guias"]
summary: "Ajustes de zram-generator, prioridad de swap, swappiness y vfs_cache_pressure para que ZRAM trabaje de verdad en Arch Linux."
---
ZRAM comprime parte de la RAM y la usa como swap. Bien configurada es la diferencia entre que el sistema aguante una sesión pesada o que empiece a golpear el disco. Estos son los ajustes que aplico en Arch Linux.

## Desactiva el swap de ZRAM antes de cambiar la configuración

```bash
sudo swapoff /dev/zram0
```

## Ajusta el tamaño y el algoritmo de compresión

```bash
sudo tee /etc/systemd/zram-generator.conf <<EOF
[zram0]
zram-size = ram / 3
compression-algorithm = zstd
EOF
```

Con `zram-generator` el tamaño se calcula sobre la RAM total. Un tercio es un punto de partida razonable: si tienes mucha memoria puedes bajarlo, y si vas justo, subirlo.

## Reinicia el servicio para aplicar los cambios

```bash
sudo systemctl restart systemd-zram-setup@zram0.service
```

## Sube la prioridad del swap

```bash
sudo swapon --priority 32767 /dev/zram0
```

Una prioridad alta hace que el kernel prefiera ZRAM antes que cualquier swap sobre disco.

## swappiness y presión de caché

```bash
echo 100 | sudo tee /proc/sys/vm/swappiness
echo 50 | sudo tee /proc/sys/vm/vfs_cache_pressure
```

`swappiness=100` empuja al kernel a usar el swap comprimido en lugar de descartar páginas. Sobre `vfs_cache_pressure` hay que tener cuidado, porque el apunte original decía que bajarlo «libera espacio en RAM» y es justo al revés: ese valor controla con qué agresividad el kernel reclama dentries e inodos, así que por debajo de 100 los conserva más tiempo en caché. Con 50 estás *protegiendo* la caché, no liberándola.

## Verifica que todo quedó bien

```bash
cat /proc/swaps && free -h
```

## Prueba con carga real

```bash
stress-ng --vm 2 --vm-bytes 2G --timeout 20s
```

Si no tienes `stress-ng`, instálalo con `sudo pacman -S stress-ng`.

Un detalle: los valores de `/proc/sys/vm/` se pierden al reiniciar. Si quieres que persistan, déjalos en un archivo bajo `/etc/sysctl.d/`.
