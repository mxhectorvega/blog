---
title: "LXQt 1.4.0 con distintos gestores de ventanas: consumo y Wayland"
date: 2023-11-07T16:03:54-06:00
draft: false
tags: ["lxqt", "arch linux", "wayland", "xorg", "labwc"]
categories: ["guias"]
summary: "Probé LXQt 1.4.0 con picom, xfwm4, kwin, LabWC, i3 y Openbox. El consumo de RAM se mantuvo entre 400 y 500 MB sobre Xorg, y en ese momento Wayland en LXQt/XFCE aún no era funcional."
---
## Pruebas con gestores de ventanas
Estuve un rato probando LXQt 1.4.0 con diferentes gestores de ventanas:
- picom (solo compositor para blur)
- xfwm4 (WM)
- kwin (WM)
- LabWC (Wayland experimental)
- i3 (WM)
- Openbox (WM)

## Consumo de RAM
Me sorprendió el consumo: oscilaba entre 400 y 500 MB con cualquiera de los gestores sobre Xorg. Para un entorno ligero, es un rango bastante bueno.

## Buscando Wayland en LXQt/XFCE
En ese momento buscaba una implementación temprana o fresca de Wayland en LXQt o XFCE, pero no había nada relativamente funcional.

*Actualizado (2026): LXQt 2.x y XFCE 4.20+ ya tienen soporte Wayland experimental; LabWC es una opción más estable hoy. Ya hay implementaciones más funcionales que en 2023, aunque no perfectas.*
