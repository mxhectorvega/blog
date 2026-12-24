---
title: "Reparar paquetes de Arch cuando se corta la instalación"
date: 2022-04-26T18:02:45-06:00
draft: false
tags: ["arch", "linux", "pacman", "troubleshooting"]
categories: ["guias"]
summary: "Qué hacer cuando una instalación se interrumpe (o se acaba la batería del portátil) y pacman queda con paquetes a medias: forzar la sobreescritura de archivos."
---
A veces una instalación se corta a medias —porque se fue la luz o porque la batería del portátil se agotó— y `pacman` queda con paquetes a medio escribir. La solución es forzar la sobreescritura de archivos.

## Paquetes locales

```bash
sudo pacman -U --overwrite=/* nombre_del_paquete
```

## Paquetes desde repositorios

```bash
sudo pacman -S --overwrite=/* nombre_Del_paquete
```

Créditos: @KF_Art7
