---
title: "Comprobar que tu sistema bajo GNU Linux cuenta con aceleración grafica"
date: 2023-01-17T12:47:22-06:00
draft: true
tags: ["arch"]
categories: ["guias"]
summary: "COMPROBAR QUE TU SISTEMA BAJO GNU LINUX CUENTA CON ACELERACIÓN GRAFICA: Arch: sudo pacman -S glxinfo glxinfo | grep…"
---
Arch:

```
sudo pacman -S glxinfo
glxinfo | grep direct 
```

o de un modo grafico con:

```
glxgears
```

![Comprobar que tu sistema bajo GNU Linux cuenta con aceleración grafica](/images/telegram/photo_205@17-01-2023_12-47-22.jpg)
