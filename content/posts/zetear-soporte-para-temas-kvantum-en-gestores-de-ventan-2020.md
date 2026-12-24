---
title: "Soporte de temas Kvantum fuera de KDE"
date: 2020-10-05T00:31:52-06:00
draft: false
tags: ["arch linux", "qt", "kvantum", "qt5ct", "temas"]
categories: ["guias"]
summary: "Instala qt5ct y kvantum-qt5 para aplicar temas Qt en gestores de ventanas o entornos que no son KDE."
---
Si usas un gestor de ventanas ligero o un entorno que no es KDE, las apps Qt se ven con el tema por defecto. Con **qt5ct** y **Kvantum** puedes aplicarles temas sin arrastrar todo Plasma.

## Instalar lo necesario

```bash
sudo pacman -S qt5ct kvantum-qt5
```

## Indicar el tema de plataforma

Agrega la línea en tu archivo de inicio, ya sea `.xinitrc`, `.xprofile` o `.zprofile`:

```bash
export QT_QPA_PLATFORMTHEME="qt5ct"
```

Después abre `qt5ct` para elegir el estilo y `kvantummanager` para seleccionar el tema de Kvantum.

Nota: los temas se descargan de forma manual.

*Actualizado (2026): para aplicaciones Qt6 el paquete es `qt6ct` y la variable debe apuntar a `QT_QPA_PLATFORMTHEME=qt6ct`; Kvantum sigue en los repos oficiales como `kvantum` y `kvantum-qt5`.*
