---
title: "Ver YouTube y otras plataformas en MPV"
date: 2020-10-04T23:42:14-06:00
draft: false
tags: ["mpv", "yt-dlp", "youtube", "terminal"]
categories: ["guias"]
summary: "Reproducir vídeos y livestreams en MPV eligiendo formato, o descargarlos con yt-dlp."
---
## Reproducir directamente en MPV

Si ya sabes en qué calidad lo quieres ver:

```bash
mpv --ytdl-format=360p <link>
```

## Si no sabes el formato

Basta con pasarle el enlace a mpv, que ya se encarga de resolverlo:

```bash
mpv <link>
```

## Si lo que quieres es descargarlo

Primero lista los formatos disponibles:

```bash
yt-dlp -F <link>
```

Y luego bajas el que te interese con `yt-dlp -f <id> <link>`.

*Actualizado (2026): `youtube-dl` está prácticamente abandonado y hoy se usa `yt-dlp`. MPV ya lo utiliza internamente, así que no hace falta indicarle nada. En la entrada original aparecía `mpv youtube-dl <link>`, que no es correcto: mpv interpretaría `youtube-dl` como un archivo.*
