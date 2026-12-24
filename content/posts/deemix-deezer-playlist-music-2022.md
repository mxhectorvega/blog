---
title: "Descargar playlists de Deezer con deemix"
date: 2022-08-03T12:39:57-06:00
draft: false
tags: ["deemix", "deezer", "musica", "cli"]
categories: ["guias"]
summary: "Comando para bajar una playlist de Deezer en 320 kbps al directorio ~/Música/deemix/ usando deemix y un token de terceros."
---
## Descargar una playlist de Deezer con deemix

Para bajar una *playlist* de Deezer al directorio `~/Música/deemix/`:

```bash
curl -s "https://jorgemoncada.com/token/arl.txt" | deemix --portable -b 320kbps --path ~/Música/deemix/ URL
```

Referencias:
- [Canal](https://t.me/c/1798293751/6198).
- [Página del manual de ayuda](https://linuxcommandlibrary.com/man/deemix).
