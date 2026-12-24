---
title: "Instalar en OBS studio plugin vts (ecualizador) nativo en Linux"
date: 2023-04-17T22:18:25-06:00
draft: true
tags: ["arch", "video"]
categories: ["guias"]
summary: "INSTALAR EN OBS STUDIO PLUGIN VTS (ECUALIZADOR) NATIVO EN LINUX Descargue y descomprima el archivo:…"
---
Descargue y descomprima el archivo:

```
https://sourceforge.net/projects/lsp-plugins/files/lsp-plugins/1.2.6/Linux-x86_64/lsp-plugins-vst2-1.2.6-Linux-x86_64.tar.gz/download
```

Copie al directorio $HOME/.vts/ (aplica para flatpak y nativo):

```
mkdir $HOME/.vst
cp -R $HOME/Descargas/lsp-plugins-vst2-1.2.6-Linux-x86_64/usr/lib/vst/ $HOME/.vst/
```

**Nativo:**
Toma automáticamente el plugin, llamándolo desde el panel filtros.

**Flatpak:**
Deberá ajustar desde FLASEAL (Administrar permisos de Flatpak) la variable de entorno:

```
VST_PATH=$HOME/.vst
```

**Fuente:**
[lsp-plug.in](lsp-plug.in)

![Instalar en OBS studio plugin vts (ecualizador) nativo en Linux](/images/telegram/photo_221@17-04-2023_22-18-25.jpg)
