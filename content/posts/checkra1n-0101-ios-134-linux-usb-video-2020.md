---
title: "Checkra1n 0.10.1 para iOS 13.4 y 13.4.5 desde USB"
date: 2020-04-08T21:58:31-07:00
draft: false
tags: ["ios", "checkra1n", "linux", "usb", "video"]
categories: ["video"]
summary: "La solucion al problema de incompatibilidad que dejo el cambio de version: checkra1n 0.10.1 llevado a un USB, para iOS 13.4 y 13.4.5. Acompana al video del mismo nombre (6:47)."
---

Este post acompana al video **TUTORIAL JAIBREAK CHECKRA1N 0.10.1 IOS 13.4 - 13.4.5 LINUX USB** (6:47, publicado el 8 de abril de 2020). Es el cierre de la serie de 2020: el video que reconoce que lo anterior dejó de funcionar y publica la versión que sí funcionaba ese día.

## Qué resuelve

```text
la version nueva del sistema rompio la herramienta
-> el USB que ya funcionaba dejo de arrancar el entorno
-> hace falta la version nueva de la herramienta
   y hay dos imagenes distintas (equipos AMD / Intel)
```

El valor del video no es el procedimiento —que es el mismo— sino **la documentación de la incompatibilidad**: qué se rompió, con qué versión, y qué reemplazo lo arregla.

## Lo que cubre el video

- **El diagnóstico del problema:** la imagen anterior quedó incompatible con el cambio de versión.
- **El reemplazo:** la imagen con la herramienta 0.10.1, con **dos variantes según el procesador** (una para equipos AMD y otra para Intel). Ese detalle es importante y aparece en la descripción original.
- **El grabador de imágenes**, tanto para Windows como para Linux, para preparar el USB.
- **La nota que resuelve dudas:** si ya usas Linux, el procedimiento es el mismo; no hay una versión especial.

## Notas

- **La bifurcación AMD/Intel no es un capricho del video.** Es un síntoma clásico de herramientas de bajo nivel: dependen del conjunto de instrucciones del equipo, y de ahí que existan builds separados.
- **El resto del procedimiento se mantiene igual que en los videos anteriores**: USB, arranque desde la memoria, ejecución en el entorno mínimo. Eso es lo que hace que este post se lea como la cuarta iteración de una misma idea.

## Lo que diría hoy

- **Todo esto es de 2020 y de iOS 13.x.** Las herramientas de esa generación no corren hoy ni en los sistemas de hoy.
- **Lo que se queda como aprendizaje:** cuando un procedimiento depende de versiones, la documentación útil no es "cómo se hace" sino **"qué cambió y con qué se reemplaza"**. Este video es exactamente eso.

## Ver también

- [Checkra1n desde un USB de 1 GB, sin perder Windows](/posts/checkra1n-linux-usb-minimo-video-2020/) — la versión anterior del método.
- [iCloud bypass en iOS 13.4.x con RA1NUSB: lo que documentaba el video](/posts/icloud-bypass-ios-134-ra1nusb-video-2020/) — el video del día anterior, con el mismo cambio de versión de fondo.
