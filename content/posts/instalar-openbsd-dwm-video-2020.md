---
title: "Instalar OpenBSD en 8 minutos, con dwm"
date: 2020-09-26T01:47:30-07:00
draft: false
tags: ["openbsd", "bsd", "dwm", "instalacion", "video"]
categories: ["video"]
summary: "El hermano obsesionado con la seguridad: instalacion de OpenBSD y su primer entorno con dwm. Acompana al video del mismo nombre (8:46)."
---

Este post acompana al video **GUIA DE INSTALACION OPENBSD** (8:46, publicado el 26 de septiembre de 2020), y es la pareja del de FreeBSD: mismo día, misma promesa de corto (8 minutos), un sistema distinto con sus propias obsesiones.

## Qué resuelve

```text
OpenBSD se instala con su propio texto: cada decision se pregunta
en consola, y el que no lo conoce termina respondiendo por defecto
y con un sistema que arranca a la mitad
```

OpenBSD es BSD con una prioridad explícita en seguridad y en software correcto. Eso cambia el carácter de la instalación: es austera, sin adornos, y asume que le vas a prestar atención. El video hace el trabajo de traducirla.

## Lo que cubre el video

- **Los discos**: nombrar y usar el disco correcto, que es el paso donde más gente se equivoca (y donde equivocarse tiene consecuencias).
- **El esquema de particiones** que propone el instalador y cuándo conviene aceptarlo.
- **La red** y los **servicios** que se habilitan durante la instalación.
- **El usuario** y su contraseña, además de la de root.
- **Los conjuntos de paquetes** (el sistema base y sus archivos).
- **`dwm` como entorno**, igual que en FreeBSD: mínimo, compilado desde su código, con `dmenu` como lanzador.

## Los pasos (el esqueleto)

```sh
# durante la instalacion las decisiones que importan:
#   disco correcto -> particiones -> red -> root -> usuario -> servicios

# ya instalado: paquetes y entorno minimo
# (OpenBSD trae su propio gestor de paquetes, no es apt ni pacman)
pkg_add xorg dwm dmenu
```

## Notas y requisitos

- **El disco correcto es lo único irreversible.** Si no estás seguro de cuál es, párate y averígualo: el instalador escribe lo que le digas.
- **Los conjuntos `*` tienen que bajar todos.** Un sistema base incompleto arranca raro y no siempre te dice por qué.
- **Sin adornos, es ventaja.** Lo que en otras distribuciones son tres pantallas de bienvenida aquí es una pregunta de sí o no: el sistema es pequeño y sabes exactamente qué tiene.

## Lo que diría hoy

- **El video documenta el camino, no la versión.** Los nombres y menús cambian entre versiones de OpenBSD; valida contra la documentación oficial de la versión que instales.
- **La lección, la misma que con FreeBSD:** instalar un Unix que no es Linux y dejarle un escritorio funcional te enseña más sobre tu sistema operativo de todos los días que una docena de tutoriales de escritorio.
- **Y una que se mantiene:** un entorno minimalista (`dwm` más `dmenu`) sigue siendo una forma perfectamente seria de trabajar, no una curiosidad.

## Ver también

- [Instalar FreeBSD con dwm](/posts/instalar-freebsd-dwm-video-2020/) — la pareja de este video.
- [Instalar bspwm compilando en Arch](/posts/instalar-bspwm-arch-compilando-video-2020/) — el mismo entorno minimalista, en Linux.
