---
title: "rsync: copia archivos locales y remotos con estas opciones"
date: 2023-12-26T12:33:27-06:00
draft: false
tags: ["linux", "rsync", "terminal", "backup"]
categories: ["guias"]
summary: "Chuleta de las banderas de rsync que uso siempre (-v, -r, -a, -z, -h, -P) con ejemplos de copia local y remota listos para pegar."
---
rsync es de esas herramientas que uno acaba usando toda la vida, tanto para respaldos locales como para mover cosas entre servidores. Estas son las banderas que siempre termino necesitando.

## Opciones básicas

```bash
-v
```
Salida verbose: muestra información detallada sobre la transferencia.

```bash
-r
```
Copia los datos de forma recursiva, pero no conserva marcas de tiempo ni permisos mientras transfiere.

```bash
-a
```
Modo archivo: copia recursiva y además conserva enlaces simbólicos, permisos de archivos, propietario de usuarios y grupos, y marcas de tiempo.

```bash
-z
```
Comprime los archivos durante la transferencia para reducir el uso de red.

```bash
-h
```
Muestra los números en un formato legible para humanos.

```bash
-P
```
Muestra el progreso durante la transferencia (y permite reanudarla si se corta).

## Ejemplos

Copia local:

```bash
rsync -avzh -P /media/datos $HOME/datos
```

Copia remota:

```bash
rsync -avzh -P /media/datos server@0.0.0.0:/home/server/datos
```

![rsync: copia archivos locales y remotos con estas opciones](/images/telegram/photo_240@26-12-2023_12-33-27.jpg)
