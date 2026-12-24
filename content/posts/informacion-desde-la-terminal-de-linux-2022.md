---
title: "Sacar información del sistema desde la terminal de Linux"
date: 2022-03-28T18:36:54-06:00
draft: false
tags: ["linux", "terminal", "comandos", "sistema"]
categories: ["guias"]
summary: "Recopilación de comandos útiles para consultar hardware, red, memoria, gráficos y más desde la terminal."
---
Hay comandos que uso casi a diario para revisar cómo está mi equipo sin abrir ninguna interfaz gráfica. Aquí va una lista de los que más me sirven.

## Fecha, hora y calendario

```bash
date          # hora y fecha actual
cal           # calendario del mes actual
cal 2019      # calendario de un año concreto
```

## Clima desde la terminal

```bash
curl wttr.in              # previsión meteorológica
curl wttr.in/sincelejo    # previsión de una ciudad concreta
```

## Usuarios

```bash
who -a     # usuarios conectados y tiempo de uso
whoami     # nombre del usuario conectado
```

## Hardware

```bash
sensors    # temperatura
lscpu      # información del procesador
lspci      # información de buses PCI
lsscsi     # dispositivos SCSI (DVD, discos duros)
```

`lsscsi` requiere instalar [este paquete](https://archlinux.org/packages/extra/x86_64/lsscsi/).

## Almacenamiento y memoria

```bash
df -h      # particiones, puntos de montaje y espacio usado/disponible
free -mh   # cantidad de RAM y SWAP
lsblk      # particiones del disco y otros dispositivos de almacenamiento
```

## Red

```bash
lspci | grep 'Ethernet\|Network'   # dispositivos de red PCI
lsusb | grep 'Ethernet\|Network'   # dispositivos de red USB
ip route                            # tabla de enrutamiento
drill @192.168.85.x                # servidor DNS
```

## Gráficos

```bash
timeout 60 glxgears        # frames por segundo
glxinfo | grep -i render   # verificar soporte de gráficos
glxinfo | grep OpenGL
xrandr | grep '*'          # resolución actual (Xorg)
lspci | awk -F ": " '/VGA|3D/{print $2}'   # gráfica instalada
```

## Sistema y kernel

```bash
uname -snrmo   # kernel, hardware, host y sistema operativo
stat -c %w /   # antigüedad del sistema instalado
```

Para ver la fecha de instalación de forma más legible:

```bash
ls -lct --time-style=+"%d-%m-%Y %H:%M:%S" / | tail -l | awk '{print $6, $7, $8}'
```

## Aplicaciones abiertas (Sway)

```bash
swaymsg -t get_tree | grep 'app_id\|class' | uniq
```

## Referencias

- [computernewage.com](https://computernewage.com/2013/04/21/como-obtener-informacion-del-sistema-desde-la-terminal-de-linux/#cal)
- Más información del sistema en [https://pastebin.com/9itu8v0w](https://pastebin.com/9itu8v0w)
