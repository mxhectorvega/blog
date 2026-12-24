---
title: "Configurar sidebar, statusbar y tabs en Sublime Text"
date: 2020-10-05T00:02:29-06:00
draft: false
tags: ["sublime text", "linux", "personalizacion", "temas"]
categories: ["guias"]
summary: "Un tema propio para cambiar la tipografía del sidebar, las pestañas y la barra de estado en Sublime Text, con el archivo Adaptive.sublime-theme."
---
Si te molesta la tipografía por defecto de Sublime Text, se puede cambiar la del sidebar, las pestañas y la barra de estado con un tema propio.

## Crear el tema

Crea (o edita) el archivo `Adaptive.sublime-theme` dentro de `Packages/User/`:

```
~/.config/sublime-text/Packages/User/Adaptive.sublime-theme
```

## Contenido

```json
[
  {
    "class": "sidebar_label",
    "font.face": "terminus",
    "font.bold": false,
    "font.size": 12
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
  }
]
```

Guarda y Sublime aplica los cambios al vuelo. Si no ves nada, revisa que el nombre del archivo sea exactamente ese.

**Nota:** la configuración sirve igual en otras distribuciones GNU/Linux.

*Actualizado (2026): la ruta original era `.config/sublime-text-3/`, de Sublime Text 3. La versión actual es Sublime Text 4 y usa `.config/sublime-text/`. También quité las comas finales del JSON para que sea válido en cualquier editor.*
