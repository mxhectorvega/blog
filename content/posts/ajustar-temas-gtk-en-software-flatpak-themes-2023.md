---
title: "Cómo aplicar tus temas GTK a las aplicaciones de Flatpak"
date: 2023-11-22T18:57:54-06:00
draft: false
tags: ["flatpak", "gtk", "linux", "temas"]
categories: ["guias"]
summary: "Copia tus temas e iconos al home y dale acceso al sandbox de Flatpak para que las apps se vean igual que el resto del escritorio."
---
Las aplicaciones instaladas como Flatpak viven en un sandbox y no ven tus temas en `~/.themes` ni tus iconos en `~/.icons`, así que terminan con el aspecto por defecto aunque el resto del escritorio se vea distinto. La solución es copiar los temas a tu home y darle acceso al sandbox.

## Copiar los temas a tu home

```bash
mkdir -p $HOME/.{themes,icons}/
```

```bash
cp -rf /usr/share/themes/* $HOME/.themes
cp -rf /usr/share/icons/* $HOME/.icons
```

## Dar acceso a Flatpak

```bash
sudo flatpak override --filesystem=$HOME/.themes
sudo flatpak override --filesystem=$HOME/.icons
sudo flatpak override --filesystem=xdg-config/gtk-2.0:ro
sudo flatpak override --filesystem=xdg-config/gtk-3.0:ro
sudo flatpak override --filesystem=xdg-config/gtk-4.0:ro
```

## Revertir los permisos

```bash
sudo flatpak override  --reset
```

## Enlazar los temas de GTK

```bash
ln -s "$HOME/.themes/$(dconf read /org/gnome/desktop/interface/gtk-theme | tr -d "''")/gtk-2.0" "$HOME/.config/gtk-2.0"
ln -s "$HOME/.themes/$(dconf read /org/gnome/desktop/interface/gtk-theme | tr -d "''")/gtk-3.0" "$HOME/.config/gtk-3.0"
ln -s "$HOME/.themes/$(dconf read /org/gnome/desktop/interface/gtk-theme | tr -d "''")/gtk-4.0" "$HOME/.config/gtk-4.0"
```

## Revertir los enlaces simbólicos

```bash
unlink .config/gtk-2.0
unlink .config/gtk-3.0
unlink .config/gtk-4.0
```

## Si los enlaces no funcionan, copia los archivos

```bash
cp -rf "$HOME/.themes/$(dconf read /org/gnome/desktop/interface/gtk-theme | tr -d "''")/gtk-2.0" "$HOME/.config/"
cp -rf "$HOME/.themes/$(dconf read /org/gnome/desktop/interface/gtk-theme | tr -d "''")/gtk-3.0" "$HOME/.config/"
cp -rf "$HOME/.themes/$(dconf read /org/gnome/desktop/interface/gtk-theme | tr -d "''")/gtk-4.0" "$HOME/.config/"
```

Y para revertir esa copia:

```bash
rm -rf .config/gtk-*
```
