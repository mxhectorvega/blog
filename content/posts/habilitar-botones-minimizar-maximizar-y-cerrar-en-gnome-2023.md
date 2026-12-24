---
title: "Habilitar los botones minimizar, maximizar y cerrar en GNOME"
date: 2023-03-13T23:42:23-06:00
draft: false
tags: ["gnome", "linux", "gsettings", "escritorio"]
categories: ["guias"]
summary: "El comando de gsettings para mostrar los botones de minimizar, maximizar y cerrar en la barra de título de GNOME."
---
Por defecto GNOME esconde los botones de minimizar y maximizar, y a mucha gente (me incluyo) le incomoda. Se arregla con un solo comando de `gsettings`:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ":minimize,maximize,close"
```

El orden de la cadena es el orden en que aparecen los botones, y los dos puntos marcan de qué lado van. Si los quieres a la izquierda, basta con mover los dos puntos:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout "close,minimize,maximize:"
```

El cambio es inmediato, no hace falta reiniciar sesión.

*Actualizado (2026): el comando sigue siendo válido en las versiones actuales de GNOME (48/49). La clave `org.gnome.desktop.wm.preferences button-layout` no se ha movido; solo ten en cuenta que GNOME ya no se numera como "GNOME 40".*
