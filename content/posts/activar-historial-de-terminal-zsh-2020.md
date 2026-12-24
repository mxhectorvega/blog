---
title: "Activar historial de terminal Zsh"
date: 2020-10-04T23:19:34-06:00
draft: true
tags: ["arch", "terminal"]
categories: ["guias"]
summary: "ACTIVAR HISTORIAL DE TERMINAL ZSH 1. Crear o editar el archivo ~/.zshrc agregando las siguientes lineas…"
---
1. Crear o editar el archivo ~/.zshrc agregando las siguientes lineas

```
HISTFILE=~/.zsh_history
HISTSIZE=10000
SAVEHIST=1000
setopt SHARE_HISTORY
```

2. Guardar cambios y salir
