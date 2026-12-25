---
title: "Instalar FreeBSD en 10 minutos, con dwm incluido"
date: 2020-09-26T00:37:36-07:00
draft: false
tags: ["freebsd", "bsd", "dwm", "instalacion", "video"]
categories: ["video"]
summary: "Una guia rapida de instalacion de FreeBSD y su primer gestor de ventanas: dwm, en version basica. Acompana al video del mismo nombre (9:14)."
---

Este post acompana al video **GUIA DE INSTALACION FREEBSD** (9:14, publicado el 26 de septiembre de 2020). La promesa era concreta: en diez minutos tener FreeBSD instalado y con un entorno mínimo funcionando, para alguien que nunca tocó un BSD.

## Qué resuelve

```text
un Unix que no es Linux, con su propio instalador y sus propias reglas
y la barrera de siempre: no sabes donde se decide el teclado,
la red, el disco ni como se arranca un entorno grafico
```

BSD comparte filosofía con Linux y no comparte herramientas. El video va directo al camino útil: instalación base, servicios, y `dwm` como entorno de ventanas —el gestor minimalista que se compila y se configura en C— para dejar algo usable encima.

## Lo que cubre el video

- **La instalación desde el medio arrancable**, con las decisiones de disco y teclado (el paso donde se pierde la gente).
- **La red** durante la instalación.
- **El primer arranque** y la creación del usuario que no es root.
- **Los paquetes base** y, encima, el gestor de ventanas `dwm` compilado desde su código, con su archivo de configuración.
- **Cómo se arranca el entorno gráfico** en ese sistema, que no es igual que en Linux.

## Los pasos (el esqueleto)

```sh
# dentro de la instalacion, la parte critica son las decisiones:
#   disco (y su esquema), teclado, red, usuario (que NO sea root)

# ya en el sistema instalado: paquetes y entorno grafico
pkg update
pkg install xorg dwm dmenu

# y el arranque del entorno por el mecanismo que usa BSD,
# que no es systemd: se configura donde BSD manda, no donde Linux acostumbra
```

## Notas y requisitos

- **Instalador propio, no el de Linux.** Las preguntas son las mismas (teclado, red, disco) pero en otro orden y con otras respuestas válidas: leer cada pantalla es más barato que adivinar.
- **`dwm` se compila, no se configura con un archivo de texto.** Su configuración vive en su código: si quieres cambiar atajos, editas y recompilas. Eso es característica, no defecto.
- **Un usuario que no sea root** es lo primero que se crea tras instalar. En sistemas Unix heredados, trabajar como root es la forma más rápida de romper todo.

## Lo que diría hoy

- **El video sigue siendo un buen mapa** para entender que BSD se instala con su propia lógica, y que un entorno mínimo (sin escritorio completo) es perfectamente usable.
- **Lo que cambia es la versión.** Los nombres de paquetes y los menús de instalación cambian entre versiones; verifica contra la documentación de la versión que estés instalando, no contra el video.
- **La lección que se queda:** instalar un sistema ajeno a lo que ya conoces, y dejarlo con escritorio funcional en una sesión, es la forma más rápida de entenderlo.

## Ver también

- [Instalar OpenBSD con dwm](/posts/instalar-openbsd-dwm-video-2020/) — la pareja de este video.
- [Instalar bspwm compilando en Arch](/posts/instalar-bspwm-arch-compilando-video-2020/) — el mismo entorno minimalista, en Linux.
- [FreeBSD va caminando muy bien](/posts/freebsd-va-caminando-muy-bien-2026/) — donde acabo todo esto anos despues.
