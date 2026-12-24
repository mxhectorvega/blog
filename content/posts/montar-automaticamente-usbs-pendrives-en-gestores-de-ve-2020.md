---
title: "Montar automáticamente usbs (pendrives) en gestores de ventanas o de minimals"
date: 2020-12-29T09:54:25-06:00
draft: true
tags: ["arch"]
categories: ["guias"]
summary: "MONTAR AUTOMÁTICAMENTE USBS (PENDRIVES) EN GESTORES DE VENTANAS O DE MINIMALS: Instalar devmon: sudo pacman -S…"
---
Instalar devmon:

```
sudo pacman -S devmon
```

agregar al archivo de arranque:

```
devmon &
```
