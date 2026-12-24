---
title: "Abrir cualquier terminal en Nautilus (administrador de archivos GNOME cambiando una"
date: 2021-10-07T18:36:09-06:00
draft: true
tags: ["arch", "terminal", "gnome", "git", "python"]
categories: ["guias"]
summary: "Abrir cualquier terminal en Nautilus (administrador de archivos Gnome) cambiando una linea de un archivo .py…"
---
Requisitos:
Tener instalado los paquetes (según su distribución): 

```
nautilus-python, python-nautilus o python3-nautilus
```

Instalar con PIP:

```
pip install nautilus-open-any-terminal
```

Cambiar la linea 65 del archivo:
~/.local/share/nautilus-python/extensions/open_any_terminal_extension.py
Por la terminal que actualmente este usando.

**Fuente:** [github.com/Stunkymonkey/nautilus-open-any-terminal](github.com/Stunkymonkey/nautilus-open-any-terminal)

#kitty #nautilus #gnome

![Abrir cualquier terminal en Nautilus (administrador de archivos GNOME cambiando una](/images/telegram/photo_98@07-10-2021_18-36-09.jpg)
