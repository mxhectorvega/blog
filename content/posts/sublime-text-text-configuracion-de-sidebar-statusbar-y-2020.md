---
title: "Sublime Text text configuración de sidebar, statusbar y tabs en Arch Linux"
date: 2020-10-05T00:02:29-06:00
draft: true
tags: ["arch", "debian", "terminal"]
categories: ["guias"]
summary: "SUBLIME TEXT CONFIGURACIÓN DE SIDEBAR, STATUSBAR Y TABS EN ARCH LINUX 1. Crear o editar archivo…"
---
1. Crear o editar archivo `Adaptive.sublime-theme` en .config/sublime-text-3/Packages/User/

2. Agregar las siguientes lineas:

```
[
  {
    "class": "sidebar_label",
    "font.face": "terminus",
    "font.bold": false,
    "font.size": 12,
  },
  {
    "class": "tabset_control",
    "font.face": "terminus",
    "font.size": 12
  },
  {
    "class": "tab_label",
    "font.face": "terminus",
    "font.size": 12
    },
  {
    "class": "label_control",
    "font.face": "terminus",
    "font.size": 12
  },
]
```

Nota: esta configuración aplica para otras distribuciones GNU Linux
