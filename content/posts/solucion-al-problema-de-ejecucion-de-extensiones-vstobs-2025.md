---
title: "Cómo hacer funcionar los plugins VST de OBS Studio en Wayland"
date: 2025-01-10T18:02:43-06:00
draft: false
tags: ["obs-studio", "wayland", "vst", "linux", "flatpak"]
categories: ["guias"]
summary: "Solución al problema de los plugins VST que no se ejecutan en OBS Studio bajo Wayland, tanto en Flatpak como en la versión nativa."
---
Si usas OBS Studio en Wayland y los plugins VST simplemente no se ejecutan, el truco es forzar a Qt a usar el backend XCB mediante variables de entorno. Aplica igual para el paquete Flatpak y para la versión nativa.

## Flatpak

```bash
QT_SCALE_FACTOR=1.0 QT_QPA_PLATFORM=xcb flatpak run com.obsproject.Studio
```

## Nativo

```bash
QT_SCALE_FACTOR=1.0 QT_QPA_PLATFORM=xcb obs
```

## Si aun así no abre

Elimina los archivos de bloqueo del socket de Wayland:

```bash
rm -rf /var/run/user/1000/wayland-0.lock
rm -rf /var/run/user/1000/wayland-0
```

**Ojo con esto:** borrar `wayland-0` es borrar el socket de tu sesión gráfica, así que puede tumbarte el escritorio. Hazlo solo si estás seguro y, de preferencia, desde una TTY.

**Nota:** también puedes ajustar los permisos del Flatpak con Flatseal, agregando las variables de entorno a mano o desactivando el socket de Wayland.

![Cómo hacer funcionar los plugins VST de OBS Studio en Wayland](/images/telegram/photo_256@10-01-2025_18-02-43.jpg)
