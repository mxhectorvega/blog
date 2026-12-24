---
title: "Instalar WPS Office en español y su diccionario"
date: 2021-05-10T21:17:00-06:00
draft: false
tags: ["arch", "wps-office", "aur", "ofimatica"]
categories: ["guias"]
summary: "Instalar WPS Office desde AUR en Arch y agregarle a mano la interfaz y el diccionario en español."
---
WPS Office es una alternativa ligera a LibreOffice y a Microsoft Office. En Arch se instala desde AUR, pero el paquete base viene en inglés: hay que agregarle a mano el idioma y el diccionario en español.

## Instalar WPS Office

bash
yay -S wps-office ttf-wps-fonts --noeditmenu --noconfirm --needed


`ttf-wps-fonts` trae las tipografías que WPS necesita para no romper los documentos.

## Traducir la interfaz y el diccionario

Necesitas tener `unzip` instalado. Descomprime el paquete de español y copia las carpetas:

bash
unzip wps-español.zip

sudo cp -r interfaz/es_ES/ /usr/lib/office6/mui/
cp -r diccionario/es_ES/ ~/.local/share/Kingsoft/office6/dicts/


## Tipografías para tu usuario

Si quieres agregar fuentes propias, van en:

bash
~/.local/share/fonts/


Vídeo con la demostración: [https://youtu.be/DBIfHsL7AHY](https://youtu.be/DBIfHsL7AHY)
