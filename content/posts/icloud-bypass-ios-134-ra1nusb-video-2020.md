---
title: "iCloud bypass en iOS 13.4.x con RA1NUSB: lo que documentaba el video"
date: 2020-04-07T22:21:53-07:00
draft: false
tags: ["ios", "icloud", "ra1nusb", "video"]
categories: ["video"]
summary: "La documentación del procedimiento de 2020 para iOS 13.4.x con el metodo RA1NUSB preparado desde Windows: requisitos del BIOS, orden y notas. Acompana al video del mismo nombre (15:38)."
---

Este post acompana al video **ICLOUD BYPASS IOS 13.4.X TUTORIAL EN ESPAÑOL RA1NUSB** (15:38, publicado el 7 de abril de 2020). Igual que la entrada de la versión 13.3, esto es **documentación de lo que el video cubría**, no una receta vigente: es material de 2020 sobre una versión de iOS que ya no existe.

## Qué documentaba el video

La versión 13.4 del sistema rompió los procedimientos anteriores, y el video documenta el ajuste al método con USB. Los requisitos que publiqué, en su orden, son la parte más útil de todo el asunto:

```text
REQUISITOS DEL BIOS
  1. Tener activadas las dos virtualizaciones (VT-x y VT-d o AMD-V)
  2. Desactivar el arranque seguro (Secure Boot)
  3. Activar el arranque de USB legado (legacy)

ANTES DE EMPEZAR
  instalar Python

INDICACIONES
  1. El dispositivo debe estar RESTAURADO con su IPSW correspondiente
  2. Preparar el USB (metodo RA1NUSB) con el grabador de imagenes
```

## Por qué vale la pena leer los requisitos (y no el procedimiento)

- **La virtualización es un requisito real, no un capricho.** Varias herramientas de este tipo corren dentro de una máquina virtual mínima; sin virtualización habilitada, no arrancan. Ese detalle es cierto hoy para cualquier laboratorio de pruebas.
- **El arranque seguro es el muro.** Es exactamente el mecanismo diseñado para impedir que un sistema no firmado tome el control. Que el procedimiento empiece pidiendo desactivarlo no es casualidad: es la descripción honesta de lo que se estaba haciendo.
- **Restaurar antes de tocar nada** sigue siendo el orden correcto en cualquier intervención de este tipo: partir de un estado conocido.
- **Python como requisito** delata la naturaleza de las herramientas: scripts encadenados, sin empaquetar.

## Lo que diría hoy

- **Histórico y parchado.** iOS 13.4 existió unos meses; los exploits de esa generación están corregidos y las herramientas no corren en sistemas actuales.
- **La línea que hay que repetir:** un bypass de activación sobre un equipo que no es tuyo es otra discusión. Aquí se documenta lo que el video hacía.
- **Lo que sí se aprende:** que los procedimientos de bajo nivel dependen de un triplete exacto —sistema, firmware, herramienta— y que basta que uno cambie para tener que reescribir todo el procedimiento. Estas cuatro entradas de 2020 son justo eso: la misma cosa, cuatro veces, adaptándose a cada versión.

## Ver también

- [iCloud bypass en iOS 13.3.x desde Windows: lo que documentaba el video](/posts/tutorial-icloud-bypass-ios-133-windows-video-2020/) — la versión anterior del mismo procedimiento.
- [Checkra1n 0.10.1 para iOS 13.4 y 13.4.5 desde USB](/posts/checkra1n-0101-ios-134-linux-usb-video-2020/) — el video del día siguiente, que resuelve el mismo cambio de versión.
