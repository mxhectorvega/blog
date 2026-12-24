---
title: "Netflix y FreeBSD: seguimiento en freebsd-current"
date: 2024-04-26T09:03:02-06:00
draft: false
tags: ["freebsd", "netflix", "kernel", "desarrollo"]
categories: ["guias"]
summary: "Por qué los cambios que Netflix empuja en FreeBSD no rompen el árbol principal y qué gana el proyecto con ello."
---
## Netflix y FreeBSD

Netflix lleva años apoyándose en FreeBSD para su infraestructura de entrega de contenido, y eso se refleja en el árbol de desarrollo del proyecto. La empresa ha ido empujando cambios pensados para su caso de uso, pero con cuidado de mantenerse alineada con el código base central.

Ese equilibrio es lo interesante: sus mejoras personalizadas terminan reforzando las capacidades del sistema sin provocar una divergencia insostenible respecto a la fuente original. Así aprovechan las fortalezas de FreeBSD y, al mismo tiempo, mantienen una solución a medida para sus necesidades de alto rendimiento.

Si sigues la rama de desarrollo, vale la pena echar un ojo a lo que van moviendo por ahí.

*Actualizado (2026): la rama de desarrollo de FreeBSD se llama `main` en el repositorio de Git desde 2021, aunque se le sigue diciendo FreeBSD-CURRENT.*

![Netflix y FreeBSD: seguimiento en freebsd-current](/images/telegram/photo_249@26-04-2024_09-03-02.jpg)
