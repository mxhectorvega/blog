---
title: "Configurar una acción de Thunar para abrir la terminal en la carpeta actual"
date: 2022-01-07T01:35:24-06:00
draft: false
tags: ["thunar", "xfce", "terminal", "kitty", "linux"]
categories: ["guias"]
summary: "Cómo editar la acción personalizada de Thunar para que la terminal se abra directamente en el directorio que estás viendo."
---
## Abrir la terminal donde estoy, no en $HOME

Thunar ya trae de fábrica una acción personalizada para abrir una terminal, pero por defecto la lanza sin quedarse en la carpeta que estás viendo. Se arregla en dos minutos.

1. Abre el menú **Acciones personalizadas** (Editar → Configurar acciones personalizadas).
2. Busca la acción ya existente "Abrir una terminal aquí" y edítala.
3. Reemplaza todo el comando por esto:

```bash
sh -c 'cd %f;kitty'
```

El `%f` es el marcador que Thunar sustituye por el directorio seleccionado, así que la terminal arranca ya dentro de él. Si no usas kitty, cambia el binario por el de tu terminal (alacritty, foot, wezterm, etc.).

Guarda y prueba con clic derecho sobre una carpeta: debería abrirse la terminal en esa ruta.
