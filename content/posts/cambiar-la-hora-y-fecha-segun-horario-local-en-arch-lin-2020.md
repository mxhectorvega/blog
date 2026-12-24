---
title: "Cambiar la zona horaria en Arch Linux"
date: 2020-10-04T23:29:07-06:00
draft: false
tags: ["arch linux", "linux", "terminal"]
categories: ["guias"]
summary: "Ajusta la hora y fecha al horario local en Arch con timedatectl y reinicia el servicio de sincronización."
---
## Ajusta la zona horaria

bash
timedatectl set-timezone "America/Mexico_City" && systemctl restart systemd-timesyncd


Cambia `America/Mexico_City` por tu zona. Puedes ver las disponibles con:

bash
timedatectl list-timezones


## Verifica que quedó bien

bash
timedatectl
