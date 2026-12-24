---
title: "Comprobar aceleración gráfica en GNU/Linux"
date: 2023-01-17T12:47:22-06:00
draft: false
tags: ["Linux", "gráficos", "Arch", "mesa-utils"]
categories: ["guias"]
summary: "Cómo verificar la aceleración gráfica en Arch Linux usando glxinfo y glxgears, instalados desde mesa-utils."
---
## Arch Linux

En Arch, el paquete que incluye `glxinfo` y `glxgears` es `mesa-utils`. Instálalo con:

```bash
sudo pacman -S mesa-utils
```

Luego comprueba la aceleración directa con:

```bash
glxinfo | grep direct
```

También puedes hacer una prueba gráfica con:

```bash
glxgears
```

*Actualizado (2026): en Arch el paquete correcto es `mesa-utils`, que provee `glxinfo` y `glxgears`; antes se mencionaba `glxinfo` como paquete.*

![Comprobar aceleración gráfica en GNU/Linux](/images/telegram/photo_205@17-01-2023_12-47-22.jpg)
