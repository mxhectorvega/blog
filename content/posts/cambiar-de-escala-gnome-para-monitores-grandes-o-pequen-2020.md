---
title: "Cambiar la escala de GNOME en monitores grandes o pequeños"
date: 2020-10-04T23:27:57-06:00
draft: false
tags: ["gnome", "linux", "escritorio"]
categories: ["guias"]
summary: "Cómo ajustar el escalado de GNOME, incluyendo el escalado fraccional que scaling-factor nunca soportó."
---
## El método viejo (solo enteros)

bash
gsettings set org.gnome.desktop.interface scaling-factor 1


bash
gsettings set org.gnome.desktop.interface scaling-factor 2


`scaling-factor` solo acepta valores enteros, así que el 1.5 nunca funcionó de verdad.

## Escalado fraccional (GNOME 40 en adelante)

Activa la opción experimental:

bash
gsettings set org.gnome.mutter experimental-features "['scale-monitor-framebuffer']"


Después ve a **Configuración → Pantallas** y elige 125%, 150%, etc.

*Actualizado (2026): `scaling-factor` con 1.5 no hace nada porque el valor es entero; el escalado fraccional se maneja con `scale-monitor-framebuffer` en GNOME 40 y posteriores.*
