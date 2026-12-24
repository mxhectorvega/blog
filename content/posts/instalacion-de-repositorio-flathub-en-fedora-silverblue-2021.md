---
title: "Cómo añadir el repositorio Flathub en Fedora Silverblue"
date: 2021-09-23T17:52:39-06:00
draft: false
tags: ["fedora", "silverblue", "flatpak", "flathub", "guia"]
categories: ["guias"]
summary: "Guía rápida para habilitar Flathub en Fedora Silverblue y empezar a instalar aplicaciones flatpak."
---
## Añadir Flathub paso a paso

Abre una terminal en tu Fedora Silverblue. Luego ejecuta el siguiente comando para agregar el repositorio Flathub:

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

Te pedirá tu contraseña de usuario. Escríbela y presiona Enter.

Una vez hecho esto, podrás instalar aplicaciones desde Flathub usando GNOME Software o desde la terminal con:

```bash
flatpak install nombre_del_paquete
```

Por ejemplo, para instalar Spotify:

```bash
flatpak install flathub com.spotify.Client
```

Créditos: [youtube.com/mxhectorvega](youtube.com/mxhectorvega)

*Actualizado (2026): El comando sigue siendo el mismo en versiones actuales de Fedora Silverblue. La versión 35 ya no tiene soporte.*

![Cómo añadir el repositorio Flathub en Fedora Silverblue](/images/telegram/photo_86@23-09-2021_17-52-39.jpg)
