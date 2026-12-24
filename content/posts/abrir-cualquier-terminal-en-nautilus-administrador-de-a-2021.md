---
title: "Abrir cualquier terminal en Nautilus cambiando una línea"
date: 2021-10-07T18:36:09-06:00
draft: false
tags: ["nautilus", "gnome", "kitty", "terminal", "linux"]
categories: ["guias"]
summary: "Extensión para abrir tu terminal favorita desde el menú contextual de Nautilus, el administrador de archivos de GNOME."
---
¿Cansado de abrir la terminal a mano mientras navegas por tus carpetas? Con esta extensión puedes lanzar tu terminal favorita desde el menú contextual de Nautilus, el administrador de archivos de GNOME.

## Requisitos

Necesitas el paquete de Python para Nautilus que corresponda a tu distribución: `nautilus-python`, `python-nautilus` o `python3-nautilus`.

## Instalación

```bash
pip install nautilus-open-any-terminal
```

## Configurar tu terminal

Abre el archivo:

`~/.local/share/nautilus-python/extensions/open_any_terminal_extension.py`

y cambia la línea 65 por la terminal que estés usando (por ejemplo `kitty`).

**Fuente:** [github.com/Stunkymonkey/nautilus-open-any-terminal](https://github.com/Stunkymonkey/nautilus-open-any-terminal)

#kitty #nautilus #gnome

*Actualizado (2026): en distribuciones recientes con PEP 668, `pip install` puede estar bloqueado; usa el paquete de tu distribución o instala en un entorno virtual. El número de línea también puede variar según la versión de la extensión: busca la variable de la terminal en el archivo.*

![Abrir cualquier terminal en Nautilus cambiando una línea](/images/telegram/photo_98@07-10-2021_18-36-09.jpg)
