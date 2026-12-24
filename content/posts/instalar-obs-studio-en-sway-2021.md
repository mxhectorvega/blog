---
title: "Instalar OBS Studio en Sway"
date: 2021-11-12T19:43:40-06:00
draft: false
tags: ["obs", "sway", "wayland", "arch linux", "grabación"]
categories: ["guias"]
summary: "Guía actualizada para instalar OBS Studio en Sway y GNOME, configurar la cámara virtual y capturar pantalla vía PipeWire en 2026."
---
## Instalación

En **Sway**, para OBS con captura por PipeWire y cámara virtual:

```bash
sudo pacman -S obs-studio v4l2loopback-dkms xdg-desktop-portal-wlr --needed --noconfirm
```

En **GNOME**:

```bash
sudo pacman -S obs-studio v4l2loopback-dkms xdg-desktop-portal-gnome --needed --noconfirm
```

Si usabas los plugins antiguos (`obs-v4l2sink`, `wlrobs`, `obs-gnome-screencast`), revisa su estado: hoy OBS Studio ya integra cámara virtual y captura de pantalla vía PipeWire.

## Variable de entorno para Qt

Puedes forzar el backend Wayland para OBS con un alias en `~/.bashrc`:

```bash
alias obs="QT_QPA_PLATFORM=wayland-egl obs"
```

También puedes definirlo en tu archivo de variables de entorno preferido.

## Módulo del kernel

Carga el módulo manualmente:

```bash
modprobe v4l2loopback
```

O déjalo cargado al arranque en `/etc/modules-load.d/obs-v4l2sink.conf`:

```bash
# Cargar módulo en el arranque.
v4l2loopback
```

## Configurar para transmisiones

En OBS moderno, usa **Iniciar cámara virtual** desde los controles. Si aún usas el plugin v4l2sink, ve a *Herramientas* > *v4l2sink*, establece `patch device` en `/dev/video2` y elige `YUV420` si usas *x264* o `NV12` si usas **VAAPI**. Luego pulsa `Start` y cierra con *Esc*.

Para capturar pantalla en Sway, añade una fuente de tipo **Captura de pantalla (PipeWire)** y selecciona la salida que quieras compartir.

*Actualizado (2026): OBS Studio ya incluye cámara virtual y captura PipeWire; en Sway instala `xdg-desktop-portal-wlr` y en GNOME `xdg-desktop-portal-gnome`. Los plugins `obs-v4l2sink`, `wlrobs` y `obs-gnome-screencast` quedaron obsoletos o sin mantenimiento.*
