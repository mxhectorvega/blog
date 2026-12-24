---
title: "Ejecutar software GUI en WSL Arch Linux en Windows 11."
date: 2022-02-12T03:47:23-06:00
draft: true
tags: ["arch", "terminal", "x11", "windows"]
categories: ["guias"]
summary: "Ejecutar software GUI en WSL ArchLinux en Windows 11. Editar el archivo .bashrc de tu cuenta de usuario, agregando…"
---
Editar el archivo .bashrc de tu cuenta de usuario, agregando las siguientes lineas:

```
#WSL Xorg
export DISPLAY="grep nameserver /etc/resolv.conf | sed 's/nameserver //':0"
export DISPLAY="sed -n 's/nameserver //p' /etc/resolv.conf:0"
export DISPLAY=$(ip route|awk '/^default/{print $3}'):0.0
```

Descargar el software y ejecutar:

```
VcXsrv (windows xserver)
```

**NOTA:** *para ejecutar el sotware es necesario hacerlo desde la terminal.*

![Ejecutar software GUI en WSL Arch Linux en Windows 11.](/images/telegram/photo_123@12-02-2022_03-47-23.jpg)
