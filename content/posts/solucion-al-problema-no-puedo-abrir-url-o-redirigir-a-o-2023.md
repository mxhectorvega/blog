---
title: "Solución al problema \"no puedo abrir url o redirigir a otra app desde software FLATPAK"
date: 2023-04-02T18:04:22-06:00
draft: true
tags: ["arch", "wayland", "video", "git"]
categories: ["guias"]
summary: "SOLUCIÓN AL PROBLEMA \"NO PUEDO ABRIR URL O REDIRIGIR A OTRA APP DESDE SOFTWARE FLATPAK EN GESTORES DE VENTANAS…"
---
*En mi caso telegram de flatpak en hyprlandWM, no podía abrir las url  con un clic y el sofwtare vsCodium no podía abrir archivos individuales, así como no lanzar el navegador para una autentificación github para sincronizar el token.*

Instale el portal **xdg-desktop-portal-gtk** y colocando la linea correspondiente para el arranque automático desde la configuración del Gestor de Ventanas Hyprland

```
exec-once=/usr/lib/xdg-desktop-portal-gtk
```

**NOTA:** el paquete **xdg-desktop-portal-wlr** solo sirve para que OBS Studio o el Administrador de escritorio remoto detecte la pantalla en WAYLAND.
