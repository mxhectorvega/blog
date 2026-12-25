---
title: "Checkra1n desde un USB de 1 GB, sin perder Windows"
date: 2020-02-09T01:52:49-08:00
draft: false
tags: ["ios", "checkra1n", "linux", "usb", "video"]
categories: ["video"]
summary: "Jailbreak en iOS 13.3.x desde un USB minimo de 1 GB, sin Mac y sin instalar Linux en el equipo. Acompana al video del mismo nombre (7:03)."
---

Este post acompana al video **TUTORIAL CHECKRA1N LINUX EN USB SUPER FACIL IOS 13.3.X** (7:03, publicado el 9 de febrero de 2020). Es la tercera vuelta al mismo problema, y la más limpia: sin subsistema, sin particiones, sin Mac.

## Qué resuelve

La serie va afinando el mismo objetivo: **ejecutar la herramienta en hardware que no está preparado para ella**. Aquí la apuesta es la mínima: una memoria USB de 1 GB y nada más.

Ese es el punto del video: no necesitas una PC con Linux, ni una Mac, ni tocar el disco. Necesitas arrancar un sistema que sí corre la herramienta.

## Lo que cubre el video

- **Los requisitos, literalmente:**
  ```text
  memoria USB de 1 GB como minimo
  la imagen del entorno (Checkn1x)
  el grabador de imagenes para prepararla desde Windows
  ```
- **La preparación del USB** con el grabador de imágenes.
- **El arranque desde el USB** y el ajuste del orden de arranque.
- **La ejecución:** entrar como `root` y llamar a la herramienta —con el detalle de pedirle que arranque el entorno gráfico, que es el paso que se olvida.
- **Los tropiezos:** cuando el dispositivo no se detecta, el remedio documentado es probar otro puerto USB hasta que aparezca.

## Notas

- **El detalle de `root`:** en el sistema del USB se trabaja como administrador, y eso es normal ahí: es un entorno desechable, no tu sistema.
- **El USB mínimo de 1 GB dice todo del diseño:** no es un Linux completo, es una imagen que arranca lo justo para hacer una cosa y ya.
- **Mint como atajo:** el video menciona que su forma particular de resolverlo era usar una distro en vivo y ejecutar la herramienta directamente. El USB es la versión portátil de la misma idea.

## Lo que diría hoy

- **Es material de 2020 y de iOS 13.3.x.** Herramientas y versiones cambiaron; esto se lee como documento histórico, no como receta.
- **Lo que se sostiene:** un medio arrancable mínimo sigue siendo la herramienta más honesta para estos casos: no toca tu sistema y hace una sola cosa.

## Ver también

- [RA1NUSB: Checkra1n desde un USB, en cualquier PC](/posts/tutorial-ra1nusb-jailbreak-ios-video-2020/) — la versión con más pasos, para comparar.
- [Checkra1n 0.10.1 para iOS 13.4 y 13.4.5 desde USB](/posts/checkra1n-0101-ios-134-linux-usb-video-2020/) — la siguiente iteración de la serie.
