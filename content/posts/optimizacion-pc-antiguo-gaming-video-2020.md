---
title: "Exprimir una PC vieja para jugar: la guía de 2020"
date: 2020-04-03T21:26:53-07:00
draft: false
tags: ["windows", "rendimiento", "gaming", "optimizacion", "video"]
categories: ["video"]
summary: "Una guia completa para sacarle el maximo a una PC antigua en Windows: limpieza del sistema, ajustes del registro y prioridades del juego. Acompana al video del mismo nombre (17:35)."
---

Este post acompana al video **GUÍA DE OPTIMIZACIÓN PARA PC ANTIGUO GAMING TUTORIAL** (17:35, publicado el 3 de abril de 2020). Es la guía más larga del canal en esa época, y la más práctica: no es teoría de rendimiento, es una lista de cosas que se pueden hacer en una tarde.

## Qué resuelve

```text
un equipo que ya no da para los juegos del momento
y una eleccion: gastar en hardware o sacarle lo que le queda
```

La guía ataca la segunda opción, y la ataca en tres frentes distintos, que es lo que la hace buena: **limpieza** (quitar lo que estorba), **ajustes del sistema** (darle prioridad al juego) y **herramientas** (medir y gobernar el rendimiento).

## Lo que cubre el video

- **Limpieza profunda del sistema** con scripts de la comunidad que quitan telemetría y software preinstalado. El video apunta a dos: el script de limpieza de Windows 10 y el paquete de debloat, ambos abiertos.
- **Ajustes del registro** para que Windows trate los juegos como una tarea de prioridad alta. Los valores que documenté:
  ```text
  Ruta: HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\
        Multimedia\SystemProfile\Tasks\Games
    GPU Priority       = 8
    Priority           = 6
  Ruta: ...\Multimedia\SystemProfile
    SystemResponsiveness = 0   (crear como DWORD 32 bits si no existe)
  ```
- **Gobierno de la energía y la frecuencia del procesador** con una herramienta de la época que permitía ajustar el estado del CPU, algo que en portátiles cambia las cosas.
- **Medición**: sin números no hay optimización, solo fe. El video insiste en medir antes y después.

## Notas y advertencias

- **`SystemResponsiveness` en 0 es una decisión, no un truco.** Le dice a Windows que reserve **menos** tiempo de CPU para tareas en segundo plano en favor del juego. En un equipo que también se usa para trabajar, puede tener consecuencias.
- **Los scripts de limpieza cortan telemetría y servicios.** Conviene leer qué hace cada uno antes de correrlo; desactivar una pieza que necesitas (actualizaciones, tienda) es un efecto secundario real.
- **Ajustar la frecuencia del CPU tiene límites.** En un equipo antiguo, el disipador y la fuente son el techo: se puede ganar rendimiento, pero por ahí no se hace milagro.

## Lo que diría hoy

- **Los tres frentes siguen siendo los correctos**: limpiar, ajustar prioridades, medir. Lo que cambió es el detalle.
- **Muchos valores del registro ya no aplican** a Windows moderno, que reescribió su planificación y su política de energía.
- **Lo que no cambia nunca:** sin medir antes y después, cualquier "optimización" es una creencia. Ese es el mensaje que sí me llevo de ese video.

## Ver también

- [AltServer y AltStore: instalar apps fuera de la tienda (sin jailbreak)](/posts/altserver-altstore-firmas-sin-jailbreak-video-2020/) — el video del mismo día, del lado del iPhone.
