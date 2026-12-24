---
title: "Instalar el plugin VST de LSP (ecualizador) en OBS Studio en Linux"
date: 2023-04-17T22:18:25-06:00
draft: false
tags: ["linux", "obs-studio", "audio", "flatpak"]
categories: ["guias"]
summary: "Cómo instalar los plugins VST de LSP en OBS Studio en Linux, tanto en la versión nativa como en Flatpak (con Flatseal)."
---
## Instalar el plugin VST de LSP (ecualizador) en OBS Studio en Linux

Descarga y descomprime el archivo:

[LSP Plugins 1.2.6 VST2 para Linux x86_64](https://sourceforge.net/projects/lsp-plugins/files/lsp-plugins/1.2.6/Linux-x86_64/lsp-plugins-vst2-1.2.6-Linux-x86_64.tar.gz/download)

Copia los plugins al directorio `$HOME/.vst/` (aplica tanto para Flatpak como para la versión nativa):

```bash
mkdir $HOME/.vst
cp -R $HOME/Descargas/lsp-plugins-vst2-1.2.6-Linux-x86_64/usr/lib/vst/ $HOME/.vst/
```

**Nativo:** OBS toma el plugin automáticamente, llamándolo desde el panel de filtros.

**Flatpak:** tendrás que ajustar la variable de entorno desde Flatseal (Administrar permisos de Flatpak):

```bash
VST_PATH=$HOME/.vst
```

**Fuente:** [lsp-plug.in](https://lsp-plug.in)

![Instalar el plugin VST de LSP (ecualizador) en OBS Studio en Linux](/images/telegram/photo_221@17-04-2023_22-18-25.jpg)
