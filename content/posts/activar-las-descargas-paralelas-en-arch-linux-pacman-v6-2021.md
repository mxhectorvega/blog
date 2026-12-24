---
title: "Activar las descargas paralelas en pacman (Arch Linux)"
date: 2021-09-30T14:59:19-06:00
draft: false
tags: ["arch", "pacman", "linux"]
categories: ["guias"]
summary: "Cómo activar ParallelDownloads en pacman y de paso dejar la salida más legible con Color, VerbosePkgLists e ILoveCandy."
---
Pacman descarga los paquetes de uno en uno por defecto. En una actualización grande eso se siente, y la solución es una sola línea en el archivo de configuración.

## Activar las descargas paralelas

Abrimos el archivo como administrador:

```bash
sudo nano -l /etc/pacman.conf
```

Dentro de la sección `[options]` agregamos:

```ini
ParallelDownloads = 5
```

El número es cuántas descargas simultáneas quieres. Yo lo tengo en 5; si tu conexión aguanta, súbelo, pero tampoco hace falta exagerar.

## Otras cosas que activo en el mismo archivo

```ini
# Personalizando pacman
Color
VerbosePkgLists
ILoveCandy
```

- `Color`: salida con colores, mucho más legible.
- `VerbosePkgLists`: muestra versión y tamaño de cada paquete antes de confirmar la instalación.
- `ILoveCandy`: cambia la barra de progreso por una estilo Pac-Man. Totalmente innecesario y totalmente necesario.

Guarda el archivo y listo: los cambios aplican la siguiente vez que corras pacman.

*Actualizado (2026): la guía original era para pacman 6.0.1. Hoy Arch va por pacman 7.x y `ParallelDownloads` sigue funcionando exactamente igual (en el archivo de ejemplo aparece comentado con valor 5). Como extra de la versión 7, las descargas se hacen con un usuario sin privilegios (`DownloadUser`, por defecto `alpm`). `Color`, `VerbosePkgLists` e `ILoveCandy` siguen vigentes.*
