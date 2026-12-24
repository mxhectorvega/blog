---
title: "macOS en Docker desde Linux con USB de iPhone y servicios de Apple"
date: 2023-03-17T20:33:23-06:00
draft: false
tags: ["macOS", "Docker", "Linux", "seguridad", "iPhone"]
categories: ["notas"]
summary: "Docker-OSX permite ejecutar macOS en un contenedor con rendimiento casi nativo, útil para investigaciones de seguridad con iMessage y USB de iPhone."
---
## macOS dentro de Docker

He visto que se puede ejecutar macOS en Docker desde Linux con un rendimiento casi nativo (usando Xorg). Suena raro, pero es real: el proyecto Docker-OSX lo hace posible.

## Para qué sirve

- Investigación de seguridad de iMessage.
- Probar el funcionamiento del USB del iPhone.
- Hacer investigaciones de seguridad en macOS usando Linux y Windows.

## Proyecto

El repositorio está en [github.com/sickcodes/Docker-OSX](github.com/sickcodes/Docker-OSX)

*Actualizado (2026): el proyecto Docker-OSX sigue disponible; revisa las versiones de macOS soportadas y los requisitos de KVM/OpenCore antes de usarlo.*

![macOS en Docker desde Linux con USB de iPhone y servicios de Apple](/images/telegram/photo_209@17-03-2023_20-33-23.jpg)
