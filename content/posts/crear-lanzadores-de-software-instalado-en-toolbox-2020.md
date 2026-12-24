---
title: "Crear lanzadores para apps instaladas en Toolbox"
date: 2020-11-30T03:25:48-06:00
draft: false
tags: ["fedora", "silverblue", "toolbox", "gnome"]
categories: ["guias"]
summary: "Cómo crear un archivo .desktop para lanzar desde el menú una app que vive dentro de un contenedor de Toolbox."
---
## Dónde va el archivo

Los lanzadores `.desktop` de tu usuario van en la carpeta de aplicaciones:

```bash
cd ~/.local/share/applications
nano mi_lanzador.desktop
```

## Contenido del lanzador

```
[Desktop Entry]
Name=st
Comment=Usar la línea de comandos
Exec=toolbox run st -e tmux
Icon=Terminal
Type=Application
```

Lo importante es que el comando empiece con `toolbox run`: así la app se ejecuta dentro del contenedor y no en el sistema base.

*Actualizado (2026): corregí la ruta a `~/.local/share/applications/` (los lanzadores no van directamente en `~/.local/share`) y arreglé el typo `tu_usuaio` → `tu_usuario`.*
