---
title: "Ejecutar aplicaciones gráficas en WSL con Arch Linux en Windows 11"
date: 2022-02-12T03:47:23-06:00
draft: false
tags: ["wsl", "arch linux", "windows 11", "xorg", "gui"]
categories: ["guias"]
summary: "Cómo hacer que las apps con interfaz gráfica de tu Arch en WSL se dibujen en Windows, corrigiendo las líneas de DISPLAY del .bashrc y usando un servidor X."
---
## El problema

Cuando usas WSL con Arch Linux y lanzas un programa con interfaz gráfica, la ventana no aparece por arte de magia en Windows. Hay que decirle a Linux dónde está el servidor X al que debe dibujar.

## Paso 1: apuntar DISPLAY hacia Windows

Edita el `.bashrc` de tu usuario y agrega estas líneas:

```bash
# WSL Xorg
export DISPLAY=$(grep nameserver /etc/resolv.conf | sed 's/nameserver //'):0
export DISPLAY=$(sed -n 's/nameserver //p' /etc/resolv.conf):0
export DISPLAY=$(ip route | awk '/^default/{print $3}'):0.0
```

Ojo: en el apunte original estas líneas estaban escritas sin el `$(...)`, así que no funcionaban; aquí van corregidas. En la práctica basta con dejar una de las tres, y la de `ip route` suele ser la más confiable.

## Paso 2: un servidor X en Windows

Descarga VcXsrv y ejecútalo antes de lanzar cualquier aplicación gráfica.

**Nota:** el software hay que arrancarlo desde la terminal, no hay atajo.

*Actualizado (2026): si estás en Windows 11 con WSLg (viene incluido desde 2021), ya no necesitas VcXsrv ni tocar `DISPLAY`: las apps gráficas funcionan directo. VcXsrv sigue existiendo, pero lleva prácticamente sin mantenimiento desde 2021, así que solo tiene sentido en Windows 10 o en configuraciones viejas.*

![Ejecutar aplicaciones gráficas en WSL con Arch Linux en Windows 11](/images/telegram/photo_123@12-02-2022_03-47-23.jpg)
