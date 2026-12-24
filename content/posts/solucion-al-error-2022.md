---
title: "Sway no arranca en una máquina virtual: cambia el adaptador de vídeo a QXL"
date: 2022-03-21T13:09:11-06:00
draft: false
tags: ["sway", "wayland", "linux", "virtualizacion"]
categories: ["guias"]
summary: "Sway se negaba a levantar dentro de una VM con Linux y la solución fue tan simple como cambiar el adaptador de vídeo virtual a QXL."
---
Tenía Sway sin arrancar dentro de una máquina virtual con Linux y al final la solución resultó ser de lo más simple.

## El arreglo

Basta con cambiar el tipo de adaptador de vídeo virtual a **QXL** en los ajustes de la máquina virtual. Nada más: con eso Sway ya levanta sin dramas.

Lo dejo anotado por si a alguien más le pasa lo mismo y se queda dando vueltas sin saber por dónde empezar.

![Sway no arranca en una máquina virtual: cambia el adaptador de vídeo a QXL](/images/telegram/photo_132@21-03-2022_13-09-11.jpg)
