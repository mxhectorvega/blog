---
title: "RA1NUSB: Checkra1n desde un USB, en cualquier PC"
date: 2020-01-20T19:07:16-08:00
draft: false
tags: ["ios", "jailbreak", "ra1nusb", "checkra1n", "video"]
categories: ["video"]
summary: "Ejecutar Checkra1n desde una memoria USB en cualquier PC, sin instalar nada en el disco. Acompana al video del mismo nombre (12:26)."
---

Este post acompana al video **TUTORIAL RA1NUSB JAILBREAK IOS 13.X EN CUALQUIER PC** (12:26, publicado el 20 de enero de 2020). Es la evolución natural del que hice días antes: si el problema era necesitar un sistema compatible, la solución fue meter ese sistema en un USB.

## Qué resuelve

La pregunta que sigue a cualquier herramienta que "no corre en mi sistema": ¿por qué instalar algo, si puedo **arrancar otra cosa** y trabajar desde ahí?

El método del video arma un USB arrancable con el entorno y la herramienta listos. Se conecta, se arranca desde el USB, se ejecuta y se acabó: la computadora queda intacta porque nunca se instaló nada en su disco.

## Lo que cubre el video

- **El armado del USB** con la imagen preparada (el método RA1NUSB), desde Windows.
- **El arranque desde el USB** y los ajustes de arranque que hacen falta para que el sistema de la memoria tome el control.
- **La ejecución de la herramienta** una vez arriba, y el orden de conexión del dispositivo.
- **Los tropiezos típicos:** el dispositivo que no se detecta, el puerto USB, y el arranque que se va al disco en lugar del USB.

## Notas de la época

- **La ventaja real era la reversibilidad.** Un USB no toca el disco de la PC: si algo falla, sacas la memoria y arrancas Windows como si nada.
- **El requisito del arranque:** cambiar el orden de arranque en la BIOS/UEFI. En muchos equipos, además, desactivar el arranque seguro para que el sistema de la memoria pueda tomar el control.
- **El detalle del método:** no es "instalar en un USB", es **arrancar el sistema desde el USB**. La diferencia explica por qué no se pierde nada del disco.

## Lo que diría hoy

- **El procedimiento es de 2020 y de iOS 13.x.** Las versiones de iOS compatibles y las herramientas cambiaron por completo; esto es documentación histórica de un momento muy concreto.
- **La idea general, en cambio, es atemporal:** un medio arrancable es la forma más limpia de probar algo sin comprometer el equipo. Es la misma razón por la que hoy un USB de diagnóstico sigue siendo lo primero que se carga.

## Ver también

- [Checkra1n en Windows: preparar la PC con el subsistema Ubuntu](/posts/checkra1n-windows-subsistema-ubuntu-video-2020/) — la versión anterior: subsistema en lugar de USB.
- [Checkra1n desde un USB de 1 GB, sin perder Windows](/posts/checkra1n-linux-usb-minimo-video-2020/) — el mismo método, pero más simple y con menos requisitos.
- [iCloud bypass en iOS 13.3.x desde Windows: lo que documentaba el video](/posts/tutorial-icloud-bypass-ios-133-windows-video-2020/) — para qué se usaba esto en la serie.
