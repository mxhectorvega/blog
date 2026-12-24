---
title: "Zetear soporte para temas Kvantum en gestores de ventanas o entornos que no sean KDE."
date: 2020-10-05T00:31:52-06:00
draft: true
tags: ["arch", "kde"]
categories: ["guias"]
summary: "ZETEAR SOPORTE PARA TEMAS KVANTUM EN GESTORES DE VENTANAS O ENTORNOS QUE NO SEAN KDE. 1. Instalar lo necesario para…"
---
1. Instalar lo necesario para el soporte de temas

```
sudo pacman -S qt5ct kvantum-qt5
```

2. Agregar la sigueinte linea en su archivo de inicio ya sea .xinitrc .xprofile .zprofile

```
export QT_QPA_PLATFORMTHEME="qt5ct"
```

Nota: los temas se descargan de manera manual.
