---
title: "Buscar e instalar extensiones de GNOME sin abrir el navegador"
date: 2021-04-22T21:13:29-06:00
draft: false
tags: ["gnome", "extensiones", "fedora silverblue", "flatpak", "linux"]
categories: ["guias"]
summary: "GetExtensions es una utilidad para buscar, instalar y gestionar extensiones de GNOME desde la terminal, útil si tu navegador está en Flatpak o usas Fedora Silverblue."
---
Si usas GNOME y quieres buscar e instalar extensiones sin abrir el navegador, esta utilidad te resuelve el trámite. Es una solución momentánea, sobre todo para quienes tienen el navegador en Flatpak y no logran que la integración con gnome-shell funcione. También le viene muy bien a los usuarios de Fedora Silverblue.

## Instalación

```bash
git clone https://github.com/ekistece/GetExtensions.git
```

```bash
pip3 install ./GetExtensions --user
```

Créditos a @nahuelgomezc, que fue quien lo compartió.

![Buscar e instalar extensiones de GNOME sin abrir el navegador](/images/telegram/photo_44@22-04-2021_21-13-29.jpg)
