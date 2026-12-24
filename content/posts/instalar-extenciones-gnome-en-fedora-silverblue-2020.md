---
title: "Cómo instalar extensiones de GNOME en Fedora Silverblue"
date: 2020-11-30T03:25:48-06:00
draft: false
tags: ["fedora", "silverblue", "gnome", "extensiones"]
categories: ["guias"]
summary: "Guía rápida para instalar las herramientas de extensiones, temas y algunas apps en Silverblue usando rpm-ostree."
---
## Antes de empezar

Fedora Silverblue tiene un sistema de archivos inmutable, así que las apps se instalan con `rpm-ostree` en lugar de `dnf`. Después de agregar paquetes hay que reiniciar para que aparezcan.

## Instalación

```bash
rpm-ostree install gnome-tweaks gnome-shell-extension-pop-shell
rpm-ostree install papirus-icon-theme materia-gtk-theme
rpm-ostree install simple-scan gnome-boxes google-chrome-unstable
systemctl reboot
```

Con esto quedan las herramientas para administrar extensiones, un par de temas y algunas apps útiles.

*Actualizado (2026): el paquete `gnome-tweak-tool` se llama ahora `gnome-tweaks` desde GNOME 3.26, así que lo cambié en el comando.*
