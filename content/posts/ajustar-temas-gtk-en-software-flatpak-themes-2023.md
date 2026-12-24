---
title: "Ajustar temas GTK en software FLATPAK themes"
date: 2023-11-22T18:57:54-06:00
draft: true
tags: ["arch", "gnome"]
categories: ["guias"]
summary: "AJUSTAR TEMAS GTK EN SOFTWARE FLATPAK THEMES Copiar los temas: mkdir -p $HOME/.{themes,icons}/ Copiar los temas: cp…"
---
Copiar los temas:

```
mkdir -p $HOME/.{themes,icons}/
```

Copiar los temas:

```
cp -rf /usr/share/themes/* $HOME/.themes
cp -rf /usr/share/icons/* $HOME/.icons
```

Aplicar los temas a flatpak:

```
sudo flatpak override --filesystem=$HOME/.themes
sudo flatpak override --filesystem=$HOME/.icons
sudo flatpak override --filesystem=xdg-config/gtk-2.0:ro
sudo flatpak override --filesystem=xdg-config/gtk-3.0:ro
sudo flatpak override --filesystem=xdg-config/gtk-4.0:ro
```

Restablecer el punto anterior:

```
sudo flatpak override  --reset
```

Aplicar enlaces simbólicos de los temas:

```
ln -s "$HOME/.themes/$(dconf read /org/gnome/desktop/interface/gtk-theme | tr -d "''")/gtk-2.0" "$HOME/.config/gtk-2.0"
ln -s "$HOME/.themes/$(dconf read /org/gnome/desktop/interface/gtk-theme | tr -d "''")/gtk-3.0" "$HOME/.config/gtk-3.0"
ln -s "$HOME/.themes/$(dconf read /org/gnome/desktop/interface/gtk-theme | tr -d "''")/gtk-4.0" "$HOME/.config/gtk-4.0"
```

Restablecer el punto anterior (enlaces simbólicos):

```
unlink .config/gtk-2.0
unlink .config/gtk-3.0
unlink .config/gtk-4.0
```

En caso de no que no funcionen bien los encases simbólicos, copie los archivos:

```
cp -rf "$HOME/.themes/$(dconf read /org/gnome/desktop/interface/gtk-theme | tr -d "''")/gtk-2.0" "$HOME/.config/"
cp -rf "$HOME/.themes/$(dconf read /org/gnome/desktop/interface/gtk-theme | tr -d "''")/gtk-3.0" "$HOME/.config/"
cp -rf "$HOME/.themes/$(dconf read /org/gnome/desktop/interface/gtk-theme | tr -d "''")/gtk-4.0" "$HOME/.config/"
```

Restablecer el punto anterior:

```
rm -rf .config/gtk-*
```
