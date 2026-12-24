---
title: "Colocar dev-icons en Neovim con (font melo) clonando repositorio"
date: 2020-10-04T23:26:45-06:00
draft: true
tags: ["arch", "git"]
categories: ["guias"]
summary: "COLOCAR DEV-ICONS EN NEOVIM CON (FONT MELO) CLONANDO REPOSITORIO 1. Crear directorio mkdir -p ~/.local/share/fonts…"
---
1. Crear directorio

```
mkdir -p ~/.local/share/fonts
```

2. Clonar repositorio, copiar archivos y agregar configuraciones

```
cd ~/.local/share/fonts && curl -fLo "Droid Sans Mono for Powerline Nerd Font Complete.otf" https://github.com/ryanoasis/nerd-fonts/raw/master/patched-fonts/DroidSansMono/complete/Droid%20Sans%20Mono%20Nerd%20Font%20Complete.otf
```
