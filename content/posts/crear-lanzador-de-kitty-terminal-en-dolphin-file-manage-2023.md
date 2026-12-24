---
title: "Lanzador de Kitty en el menú contextual de Dolphin (Plasma 6)"
date: 2023-11-26T14:44:24-06:00
draft: false
tags: ["kde", "plasma", "dolphin", "kitty", "linux"]
categories: ["guias"]
summary: "Añade una entrada 'Open Kitty Here' al menú contextual de Dolphin para abrir la terminal en la carpeta actual."
---
En Plasma 6 los menús contextuales de Dolphin cambiaron de sitio y de formato. Este lanzador añade una entrada "Open Kitty Here" al hacer clic derecho sobre una carpeta, para abrir la terminal directamente en ese directorio.

## Crear el directorio

```bash
mkdir -p $HOME/.local/share/kio/servicemenus
```

## Crear el archivo

```bash
nano $HOME/.local/share/kio/servicemenus/openKittyHere.desktop
```

Con este contenido:

```ini
[Desktop Entry]
Type=Service
X-KDE-ServiceTypes=KonqPopupMenu/Plugin
MimeType=inode/directory;
Actions=openKittyHere;
X-KDE-Priority=TopLevel

[Desktop Action openKittyHere]
TryExec=kitty
Exec=kitty %f
Name=Open Kitty Here
Icon=utilities-terminal
Comment=Opens a terminal at the current folder
```

Guarda y reinicia Dolphin (`kquitapp6 dolphin`) para que tome el cambio.

*Actualizado (2026): en Plasma 6 la ruta es `~/.local/share/kio/servicemenus` y la clave `ServiceTypes` pasó a llamarse `X-KDE-ServiceTypes`. Si sigues en Plasma 5, usa `~/.local/share/kservices5/ServiceMenus` con `ServiceTypes`.*
