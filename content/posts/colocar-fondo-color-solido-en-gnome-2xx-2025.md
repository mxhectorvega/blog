---
title: "Poner un fondo de color sólido en GNOME"
date: 2025-07-18T22:35:12-06:00
draft: false
tags: ["gnome", "gsettings", "escritorio"]
categories: ["guias"]
summary: "Dos comandos de gsettings para quitar la imagen de fondo y dejar un color sólido en GNOME."
---
Si no quieres imagen de fondo y prefieres un color plano (por ejemplo para ahorrar recursos, o simplemente porque te gusta el negro), GNOME lo permite con dos comandos de `gsettings`.

## Quitar la imagen de fondo

```bash
gsettings set org.gnome.desktop.background picture-options 'none'
```

## Definir el color

```bash
gsettings set org.gnome.desktop.background primary-color '#000000'
```

El valor va en hexadecimal, así que puedes poner cualquier color: `#1e1e2e`, `#2b2b2b`, lo que quieras. El cambio se aplica al instante, sin cerrar sesión.

Ojo con el orden: si tienes una imagen configurada y solo cambias el color, la imagen sigue ahí. Por eso el primer comando importa.

![Poner un fondo de color sólido en GNOME](/images/telegram/photo_262@18-07-2025_22-35-12.jpg)
