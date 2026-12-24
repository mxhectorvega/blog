---
title: "Colocar fondo color solido en GNOME 2x.x"
date: 2025-07-18T22:35:12-06:00
draft: true
tags: ["terminal", "gnome"]
categories: ["guias"]
summary: "Colocar fondo color solido en Gnome 2x.x Remover imagen defondo de pantalla: shell gsettings set…"
---
Remover imagen defondo de pantalla:

```shell
gsettings set org.gnome.desktop.background picture-options 'none'
```

Establecer color negro:

```shell
gsettings set org.gnome.desktop.background primary-color '#000000'
```

![Colocar fondo color solido en GNOME 2x.x](/images/telegram/photo_262@18-07-2025_22-35-12.jpg)
