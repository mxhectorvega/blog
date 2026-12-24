---
title: "Instalar OBS studio en Sway"
date: 2021-11-12T19:43:40-06:00
draft: true
tags: ["arch", "terminal", "gnome", "wayland", "video"]
categories: ["guias"]
summary: "Instalar Obs Studio en SWAY Instalación SWAY $ sudo pacman -S obs-studio v4l2loopback-dkms --needed --noconfirm ;…"
---
*Instalación*

**SWAY**

```
$ sudo pacman -S obs-studio v4l2loopback-dkms --needed --noconfirm ; paru -S obs-v4l2sink wlrobs
```

**GNOME**

```
$ sudo pacman -S obs-studio v4l2loopback-dkms --needed --noconfirm ; paru -S obs-v4l2sink obs-gnome-screencast
```

Configura la variable de entorno para aplicaciones que usan QT estableciendo un alias.

`~/.bashrc`

```
------------------------------------------
alias obs="QT_QPA_PLATFORM=wayland-egl obs"
```

O estableciéndolo en su fichero de variables de entorno preferido.

**Módulo del kernel**

Puede cargar el módulo del kernel manualmente.
`modprobe v4l2loopback`

o cargarlo en el arranque
`/etc/modules-load.d/obs-v4l2sink.conf
# Cargar módulo en el arranque.
v4l2loopback`

**Configurar para transmisiones**

Ir a *Herramientas* > *v4l2sink*
Luego establecer `patch device` en: `/dev/video2`
Y `Video Format` en `YUV420` si usan *x264* o `NV12` si usan **VAAPI**, como muestra la imagen de arriba.

Presionar en `Start`, luego la tecla *Esc* para cerrar la ventana. Ahora podrás hacer transmisiones a tu plataforma favorita.

@mxhectorvga
