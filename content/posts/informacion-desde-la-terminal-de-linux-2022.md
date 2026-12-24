---
title: "Información desde la terminal de Linux"
date: 2022-03-28T18:36:54-06:00
draft: true
tags: ["arch", "terminal", "wayland", "x11", "redes"]
categories: ["guias"]
summary: "Información desde la terminal de linux Medir temperatura sensors Hora y fecha actual date Calendario del mes actual…"
---
*Medir temperatura*
`sensors`

*Hora y fecha actual*
`date`

Calendario del mes actual
`cal`

Calendario de 2019
`cal 2019`

Previsión meteorológica
`curl wttr.in`

Previsión meteorológica de una ciudad
`curl wttr.in/sincelejo`

Usuarios conectados y tiempo de uso
`who -a`

Nombre del usuario conectado
`whoami`

Información del procesador
`lscpu`

Información de buses PCI
`lspci`

Información de dispositivos lsscsi (*Small Computer System Interface*) como DVD's y discos duros. Requiere [este paquete](https://archlinux.org/packages/community/x86_64/lsscsi/).
`lsscsi`

Particiones del sistema, puntos de montaje, espacio utilizado y disponible
`df -h`

Cantidad de memoria RAM y SWAP
`free -mh`

Particiones del disco duro y otros dispositivos de almacenamiento
`lsblk`

Nombre y versión del kernel, hardware (xi86 o x86_64), nombre del host del nodo de red y sistema operativo
`uname -snrmo`

Dispositivos de red PCI
`lspci | grep 'Ethernet\|Network'`

Dispositivos de red USB
`lsusb | grep 'Ethernet\|Network'`

Tabla de enrutamiento
`sudo route -n`

Frames por segundo
`timeout 60 glxgears`

Verificar soporte de gráficos
`$ glxinfo | grep -i render
$ glxinfo | grep OpenGL`

Resolución actual (Xorg)
`xrandr | grep '*'`

Antigüedad del sistema que tengo instalado

```
$ stat -c %w /
```

`$ ls -lct --time-style=+"%d-%m-%Y %H:%M:%S" / | tail -l | awk '{print $6, $7, $8}'`

Gráfica instalada
`$ lspci | awk -F ": " '/VGA|3D/{print $2}'`

Servidor DNS
`$ drill @192.168.85.x`

Aplicaciones ejecutándose (*sway*)

```
$ swaymsg -t get_tree | grep 'app_id\|class' | uniq
```

Referencias
- [computernewage.com](https://computernewage.com/2013/04/21/como-obtener-informacion-del-sistema-desde-la-terminal-de-linux/#cal)

Más información del sistema en [https://pastebin.com/9itu8v0w](https://pastebin.com/9itu8v0w).
