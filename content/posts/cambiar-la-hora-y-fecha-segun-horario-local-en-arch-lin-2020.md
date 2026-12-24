---
title: "Cambiar la hora y fecha según horario local en Arch Linux"
date: 2020-10-04T23:29:07-06:00
draft: true
tags: ["arch", "terminal"]
categories: ["guias"]
summary: "CAMBIAR LA HORA Y FECHA SEGÚN HORARIO LOCAL EN ARCH LINUX Ejecutar la siguiente linea en terminal: timedatectl…"
---
Ejecutar la siguiente linea en terminal:

```
timedatectl set-timezone "America/Mexico_City" && systemctl restart systemd-timesyncd
```
