---
title: "Checkra1n en Windows: preparar la PC con el subsistema Ubuntu"
date: 2020-01-14T20:57:55-08:00
draft: false
tags: ["ios", "checkra1n", "windows", "ubuntu", "wsl", "video"]
categories: ["video"]
summary: "Preparar una PC con Windows con el subsistema de Ubuntu para estar listo para Checkra1n en Linux. Acompana al video del mismo nombre (5:46)."
---

Este post acompana al video **CHECKRA1N EN WINDOWS 2020 USBMUXD LINUX UBUNTU** (5:46, publicado el 14 de enero de 2020). Es la primera pieza de una serie de 2020 sobre jailbreak y bypass en iOS 13.x, y tiene una lógica muy suya: en lugar de esperar la herramienta para Windows, dejar la PC lista con un Linux dentro.

## Qué resuelve

En enero de 2020, `checkra1n` corría en Linux y macOS, no en Windows. La pregunta del video es la que se hacía todo mundo con una PC: si no tengo Mac ni quiero particionar el disco, cómo lo hago.

La respuesta del video es la más práctica de la época: **el subsistema de Linux en Windows**. Se instala Ubuntu dentro del propio Windows —sin particionar, sin perder nada— y ahí ya corre la herramienta. Y de paso queda explicado el otro obstáculo técnico: `usbmuxd`, el servicio que deja que un programa de Linux vea el iPhone por USB, que es justo lo que no existe en Windows.

## Lo que cubre el video

- **Qué es el subsistema** y por qué sirve para este caso concreto: tener un Linux funcional sin dejar de tener Windows.
- **La instalación del subsistema** cuando todavía se hacía con pasos manuales (hoy es un comando).
- **La preparación del entorno** para que el iPhone se vea por USB desde ahí dentro.
- **Los tropiezos** de la detección del dispositivo y cómo resolverlos.

## Notas de la época

- **El subsistema era otra cosa.** En 2020 era WSL 1: el USB no se pasaba al Linux directamente, y de ahí viene buena parte del trabajo del video. Con WSL 2 y la compatibilidad actual, el camino cambió.
- **`usbmuxd` es la pieza clave.** Todo el video gira alrededor de un servicio de fondo que traduce el USB del iPhone al mundo Linux. Si no está corriendo, el teléfono "no existe".
- **La herramienta era experimental.** El propio video lo dice: se prepara el terreno para el lanzamiento oficial.

## Lo que diría hoy

- **El contexto cambió por completo.** La compatibilidad de USB en WSL 2 y las versiones modernas de la herramienta hicieron que este procedimiento sea histórico, no recomendable.
- **Lo que sí sobrevive:** la lección de que los problemas de detección de USB casi nunca son de la herramienta, sino del servicio que conecta el dispositivo con el sistema.

## Ver también

- [instalar checkra1n linux usb video 2020](/posts/checkra1n-linux-usb-minimo-video-2020/) — el siguiente paso: hacerlo sin Windows de por medio.
- [RA1NUSB: Checkra1n desde un USB, en cualquier PC](/posts/tutorial-ra1nusb-jailbreak-ios-video-2020/) — el método con todo en un USB.
