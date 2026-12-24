---
title: "Plugin nativo de OBS Studio para capturar audio con PipeWire en Linux"
date: 2023-04-02T10:01:29-06:00
draft: false
tags: ["obs studio", "pipewire", "linux", "audio", "flatpak"]
categories: ["guias"]
summary: "Cómo instalar obs-pipewire-audio-capture para capturar audio de dispositivos y aplicaciones en OBS Studio sobre PipeWire."
---
## Qué hace

Captura de dispositivos de audio y de aplicaciones para OBS Studio mediante PipeWire.

Versión 1.1.0:

```bash
wget https://github.com/dimtpap/obs-pipewire-audio-capture/releases/download/1.1.0/linux-pipewire-audio-1.1.0.tar.gz
```

Descomprime el archivo y copia el contenido de `linux-pipewire-audio/` en la carpeta que corresponda.

Paquete nativo:

```bash
~/.config/obs-studio/plugins/
```

Paquete Flatpak:

```bash
~/.var/app/com.obsproject.Studio/config/obs-studio/plugins/
```

Fuente: `github.com/dimtpap/obs-pipewire-audio-capture`
Foro: `obsproject.com/forum`

*Actualizado (2026): desde OBS Studio 30 la captura de audio por PipeWire viene integrada en el propio OBS, así que este plugin ya no es necesario en versiones recientes. Si sigues en una versión antigua, revisa la última release en GitHub antes de bajar la 1.1.0.*
