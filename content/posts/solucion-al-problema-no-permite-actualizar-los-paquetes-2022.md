---
title: "Solución al problema: no permite actualizar los paquetes en GNOME sofware y en terminal"
date: 2022-08-15T20:59:52-06:00
draft: true
tags: ["fedora", "terminal", "gnome"]
categories: ["guias"]
summary: "SOLUCIÓN AL PROBLEMA: NO PERMITE ACTUALIZAR LOS PAQUETES EN GNOME SOFWARE Y EN TERMINAL (FEDORA SILVERBLUE).…"
---
Solucionado por mi cuenta, lo que publican no lo aplique por que ademas no sabría si serviría, entonces revise un poco mas con **rpm-ostree status** y encontré que en una actualización no se termina de ejecutar **grub2-mkconfig**, así que lo que hice fue `rpm-ostree cleanup -m && rpm-ostree refresh-md && sudo grub2-mkconfig && systemctl reboot`

![Solución al problema: no permite actualizar los paquetes en GNOME sofware y en terminal](/images/telegram/photo_177@15-08-2022_20-59-52.jpg)
