---
title: "Escala fraccional para monitores grandes en GNOME"
date: 2022-07-10T08:41:41-06:00
draft: false
tags: ["gnome", "linux", "wayland", "x11", "hidpi"]
categories: ["guias"]
summary: "Cómo activar la escala fraccional en GNOME por Wayland o X11 con gsettings, y cómo restablecer el ajuste por defecto."
---
## Activar la escala fraccional en GNOME

Abre una terminal y ejecuta la línea que corresponda a tu sesión.

Para sesión Wayland:

```bash
gsettings set org.gnome.mutter experimental-features "['scale-monitor-framebuffer']"
```

Para sesión X11:

```bash
gsettings set org.gnome.mutter experimental-features "['x11-randr-fractional-scaling']"
```

Para restablecer la escala y el ajuste por defecto:

```bash
gsettings reset org.gnome.mutter experimental-features
```

![Escala fraccional para monitores grandes en GNOME](/images/telegram/photo_166@10-07-2022_08-41-41.jpg)
