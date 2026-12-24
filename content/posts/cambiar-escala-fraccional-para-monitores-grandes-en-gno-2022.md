---
title: "Cambiar escala fraccional para monitores grandes en GNOME desktop"
date: 2022-07-10T08:41:41-06:00
draft: true
tags: ["terminal", "gnome", "wayland", "x11"]
categories: ["guias"]
summary: "Cambiar escala fraccional para monitores grandes en gnome desktop Abra una terminal \"shell\" y ejecute la siguiente…"
---
Abra una terminal "shell" y ejecute la siguiente linea:

Para sesion wayland:

```
gsettings set org.gnome.mutter experimental-features "['scale-monitor-framebuffer']"
```

Para sesion x11:

```
gsettings set org.gnome.mutter experimental-features "['x11-randr-fractional-scaling']"
```

Para restablecer la escala y ajuste por defecto:

```
gsettings reset org.gnome.mutter experimental-features
```

![Cambiar escala fraccional para monitores grandes en GNOME desktop](/images/telegram/photo_166@10-07-2022_08-41-41.jpg)
