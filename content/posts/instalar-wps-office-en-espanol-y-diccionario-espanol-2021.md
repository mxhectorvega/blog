---
title: "Instalar wps office en español y diccionario español"
date: 2021-05-10T21:17:00-06:00
draft: true
tags: ["arch"]
categories: ["guias"]
summary: "Instalar Wps Office en español y diccionario Español: yay -S wps-office ttf-wps-fonts --noeditmenu --noconfirm…"
---
`yay -S wps-office ttf-wps-fonts --noeditmenu --noconfirm --needed`

Debes tener instalado unzip para descomprimir:
`unzip wps-español.zip

sudo cp -r interfaz/es_ES/  /usr/lib/office6/mui/

cp -r diccionario/es_ES/   ~/.local/share/Kingsoft/office6/dicts/`

Carpeta para guardar tipografias para nuestro usuario

`~/.local/share/fonts/`

Vídeo demostración:
[https://youtu.be/DBIfHsL7AHY](https://youtu.be/DBIfHsL7AHY)
