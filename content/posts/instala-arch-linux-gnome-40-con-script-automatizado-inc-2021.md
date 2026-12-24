---
title: "Instalar Arch Linux con GNOME usando un script automatizado"
date: 2021-04-22T21:04:30-06:00
draft: false
tags: ["arch linux", "gnome", "instalación", "script", "linux"]
categories: ["guias"]
summary: "Cómo instalé Arch Linux con GNOME desde el LiveUSB usando un script propio que pregunta lo mínimo: unidad, contraseñas, usuario, idioma y teclado."
---
Tenía pendiente documentar cómo instalé Arch Linux con GNOME usando un script que armé para no repetir todo el proceso a mano. Esto es lo que hago.

## Arrancar el LiveUSB

Con el LiveUSB de Arch Linux más reciente, lo primero es poner el teclado en español:

```bash
loadkeys es
```

## Ejecutar el script

```bash
curl https://mxhectorvega.github.io/gnome > gnome ; sh gnome
```

El script te va guiando. Primero eliges la unidad donde vas a instalar (por ejemplo `/dev/sda`) y después contestas lo que te vaya pidiendo: contraseña del administrador, nombre de usuario, contraseña del usuario, idioma y distribución de teclado.

## Cuánto tarda

Depende de tu conexión. Con 100 Mbps, en una máquina con i5 a 1.7 GHz, 8 GB de RAM y disco duro, tardó unos 13 minutos.

![Instalar Arch Linux con GNOME usando un script automatizado](/images/telegram/photo_43@22-04-2021_21-04-30.jpg)
