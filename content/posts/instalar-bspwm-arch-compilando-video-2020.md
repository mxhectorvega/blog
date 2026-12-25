---
title: "Instalar bspwm en Arch compilando los paquetes (15 minutos)"
date: 2020-09-20T17:37:36-07:00
draft: false
tags: ["arch", "bspwm", "ventanas", "video"]
categories: ["video"]
summary: "Instalacion de bspwm en Arch Linux y otras distribuciones compilando los paquetes, con la guia de mi repositorio. Acompana al video del mismo nombre (16:47)."
---

Este post acompana al video **GUIA DE INSTALACION BSPWM 15 MINUTOS EN ESPAÑOL** (16:47, publicado el 20 de septiembre de 2020). Es el complemento natural de los videos de FreeBSD y OpenBSD de esa misma semana: si ahí el objetivo era un Unix ajeno, aquí es un gestor de ventanas en tu propio sistema.

## Qué resuelve

```text
un gestor de ventanas de mosaico (bspwm) no viene en un paquete
y listo: hay que compilarlo y configurarlo
-> y eso, para quien nunca compilo, es una pared
```

bspwm es de la familia de gestores que organizan tus ventanas en mosaico: sin escritorio completo, sin arrastrar ventanas. El video hace el camino completo, compilando, para que se entienda qué se está instalando y no solo cómo copiar un comando.

## Lo que cubre el video

- **Compilar en lugar de instalar binarios**, con las dependencias del sistema (el servidor gráfico, el lanzador de aplicaciones, el capturador de teclas, las herramientas de composición).
- **La configuración inicial de bspwm**: su archivo de configuración, sus atajos, y cómo se arranca desde el sistema.
- **La guía del repositorio**: el video apunta a mi repositorio de dotfiles, que es donde están los archivos de configuración usados. Eso es lo que convierte el video en algo reproducible.
- **La comprobación**: que el gestor arranque, que el lanzador responda y que los atajos hagan lo que deben.

## Notas

- **En Arch, compilar de la fuente es el camino oficial** para paquetes que no están en los repositorios: se entiende de dónde sale cada pieza.
- **La configuración es donde está el trabajo.** Instalar bspwm es rápido; dejarlo usable (reglas de ventanas, atajos, barra) es lo que toma el tiempo.
- **Un gestor minimalista no es un capricho.** Es menos memoria, menos piezas moviéndose y control total del teclado. Ese es el argumento, y el video lo demuestra sin discursos.

## Lo que diría hoy

- **El procedimiento envejece bien porque es genérico:** dependencias, compilar, configurar, arrancar. Cambian los nombres de dos o tres paquetes; la lógica no.
- **Lo que sigue igual:** el valor está en el repositorio de configuración, no en el comando de instalación. Si vas a instalar un gestor de mosaico, clona una configuración que ya funcione y adáptala.
- **Y el enlace que se mantiene:** este video y el de los BSD son la misma lección en dos sistemas distintos —entender qué se instala y por qué— y los puedes leer seguidos.

## Ver también

- [Instalar FreeBSD con dwm](/posts/instalar-freebsd-dwm-video-2020/) — la versión en un sistema BSD.
- [Instalar OpenBSD con dwm](/posts/instalar-openbsd-dwm-video-2020/) — la misma idea con el sistema más austero.
