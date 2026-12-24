---
title: "Solución al problema de ejecución de extensiones vstobs studio en Wayland Linux"
date: 2025-01-10T18:02:43-06:00
draft: true
tags: ["arch", "terminal", "wayland", "video"]
categories: ["guias"]
summary: "SOLUCIÓN AL PROBLEMA DE EJECUCIÓN DE EXTENSIONES VSTOBS STUDIO EN WAYLAND LINUX Para solucionar el problema “no se…"
---
Para solucionar el problema “no se ejecutan las extensiones VST en OBS Studio (wayland)” deberá ejecutar con las siguientes variables de entorno, ya sea con el paquete flatpak o nativo:

Flatpak

```
QT_SCALE_FACTOR=1.0 QT_QPA_PLATFORM=xcb com.obsproject.Studio
```

Nativo

```
QT_SCALE_FACTOR=1.0 QT_QPA_PLATFORM=xcb obs
```

En caso que no abra ya habiendo colocado las variables de entorno tendrá que eliminar los siguientes archivos:

```shell
rm -rf /var/run/user/1000/wayland-0.lock
rm -rf /var/run/user/1000/wayland-0
```

**Nota:** Puede agregar las variables de entorno FLATSEAL manualmente o desactivar la casilla WAYLAND (soket).

![Solución al problema de ejecución de extensiones vstobs studio en Wayland Linux](/images/telegram/photo_256@10-01-2025_18-02-43.jpg)
