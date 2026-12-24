---
title: "Ver vídeos o livestream de YouTube y muchas otras plataformas en MPV (reproductor de"
date: 2020-10-04T23:42:14-06:00
draft: true
tags: ["terminal", "multimedia"]
categories: ["guias"]
summary: "VER VÍDEOS O LIVESTREAM DE YOUTUBE Y MUCHAS OTRAS PLATAFORMAS EN MPV (REPRODUCTOR DE VÍDEO) Ejecutar la siguiente…"
---
Ejecutar la siguiente linea en terminal si conoce el formato de vídeo en el que se va a reproducir:

```
mpv --ytdl-format=360p <link>
```

O si no conoce el formato solo escribir en la terminal:

```
mpv youtube-dl <link>
```

Si quiere descargarlo:

```
youtube-dl -F <link>
```
