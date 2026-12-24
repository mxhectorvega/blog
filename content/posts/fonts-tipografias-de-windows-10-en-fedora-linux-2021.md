---
title: "Fonts (tipografías) de Windows 10 en Fedora Linux"
date: 2021-04-26T20:52:52-06:00
draft: true
tags: ["arch", "fedora", "windows", "git"]
categories: ["guias"]
summary: "FONTS (TIPOGRAFÍAS) DE WINDOWS 10 EN FEDORA LINUX Descarga el archivo que contiene las tipografías mas importantes…"
---
Descarga el archivo que contiene las tipografías mas importantes que se usan en Windows 10:

```
git clone https://github.com/mxhectorvega/FontsWin10
```

Copiar las tipografías a el directorio ~/.local/share/fonts

```
cp -R Descargas/FontsWin10/* .local/share/fonts
```

En caso de no existir el directorio deberá de crearlo:
`mkdir ~/.local/share/fonts` 

**NOTA:** puede saltarse el paso de copiar al directorio agregando con "Font-Manager" (opcional)

![Fonts (tipografías) de Windows 10 en Fedora Linux](/images/telegram/photo_45@26-04-2021_20-52-52.jpg)
