---
title: "Instalar programas en Windows desde la terminal (winget), antes de que fuera moda"
date: 2020-06-28T14:08:01-07:00
draft: false
tags: ["windows", "winget", "terminal", "paquetes", "video"]
categories: ["video"]
summary: "Sin instaladores con publicidad y sin buscar el .exe correcto: instalar software de Windows desde la terminal con winget. Acompana al video del mismo nombre (7:13)."
---

Este post acompana al video **INSTALA APPS EN WINDOWS DESDE TERMINAL** (7:13, publicado el 28 de junio de 2020). En ese momento, instalar software en Windows seguía siendo el ritual de siempre: buscar el sitio, esquivar anuncios, bajar el instalador correcto, desmarcar las casillas de regalo. La idea del video era quitar todo eso de en medio.

## Qué resuelve

```text
1  el instalador que bajas no es el oficial (publicidad en los buscadores)
2  el .exe con casillas marcadas por defecto
3  actualizar 20 programas a mano, uno por uno
```

Un gestor de paquetes resuelve las tres de una vez: le pides el programa por nombre, lo baja de su origen y lo deja instalado o actualizado. En Linux eso lleva décadas; en Windows llegó tarde, y el video lo documenta justo cuando apareció.

## Lo que cubre el video

- **El requisito**: Windows 10 con la actualización **2004** como mínimo.
- **La descarga**: el paquete de **winget** desde su repositorio oficial.
- **La comprobación**: preguntarle al gestor qué tiene y qué versión, para saber que quedó bien.
- **La instalación por nombre**, sin abrir el navegador.
- **La actualización de lo ya instalado**, que es donde el ahorro se vuelve obvio.

## Los pasos

```powershell
# 1) revisar que el gestor responde
winget --version

# 2) buscar un programa (te muestra el id exacto)
winget search <nombre>

# 3) instalarlo
winget install <id>

# 4) ver que quedo y actualizar lo que haya
winget list
winget upgrade
winget upgrade --all
```

## Notas y requisitos

- **Windows 10 2004 o superior.** En ese momento era un requisito que dejaba fuera a muchos equipos; hoy viene de fábrica en las versiones modernas.
- **El identificador manda.** El nombre puede coincidir con varias cosas; se instala por el `id` que aparece en la búsqueda.
- **No todo está en el catálogo.** Si un programa no aparece, el instalador tradicional sigue siendo el camino.

## Lo que diría hoy

- **El enfoque envejeció bien:** instalar desde la terminal dejó de ser cosa de Linux y hoy es la vía recomendada para automatizar equipos.
- **El requisito caducó:** en Windows 10 y 11 actuales el gestor ya viene integrado.
- **Lo que sigue igual:** instalar por identificador evita el instalador con publicidad. Ese fue el punto del video y no ha cambiado.

## Ver también

- [Chocolatey: el otro gestor de paquetes para Windows](/posts/instalar-gestor-de-paquetes-chocolatey-en-windows-10-2021/) — la comparacion natural.
- [Controladores de impresora de red en GNU/Linux](/posts/controladores-impresora-red-gnu-linux-video-2023/) — el otro video sobre "instalar software que no viene soportado".
