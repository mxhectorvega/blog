---
title: "Zram eficiente y probado en Arch Linux con zram-generator"
date: 2022-01-03T22:40:51-06:00
draft: false
tags: ["arch linux", "zram", "memoria", "rendimiento", "systemd"]
categories: ["guias"]
summary: "Cómo dejar zram bien configurado en Arch Linux con zram-generator, zstd y el tamaño de la RAM como referencia."
---
## Instalar el paquete

Lo primero es traerlo desde los repos oficiales:

```bash
sudo pacman -S zram-generator
```

## Crear el archivo de configuración

Si no lo creas, el generador igual arranca con una configuración básica, pero para sacarle todo el jugo conviene definirla a mano:

```bash
sudo nano /etc/systemd/zram-generator.conf
```

## La configuración que uso

Este es el contenido que pego para tener la mejor eficiencia:

```ini
[zram0]
zram-size = ram
compression-algorithm = zstd
```

Con `zram-size = ram` el dispositivo zram toma como referencia el tamaño de la RAM, y `zstd` se encarga de comprimir. En el día a día se nota más fluidez justo cuando el sistema empieza a tirar de swap.

## Aplicar los cambios

Puedes reiniciar, o levantar el servicio a mano:

```bash
sudo systemctl daemon-reload
sudo systemctl start systemd-zram-setup@zram0.service
```

Y para confirmar que quedó activo:

```bash
zramctl
swapon --show
```

Con eso deberías ver el dispositivo zram montado como swap y con prioridad alta.
