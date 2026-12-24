---
title: "Activar el historial persistente en Zsh"
date: 2020-10-04T23:19:34-06:00
draft: false
tags: ["zsh", "terminal", "historial", "linux"]
categories: ["guias"]
summary: "Activa el historial persistente y compartido de Zsh con unas líneas en ~/.zshrc."
---
## Historial persistente en Zsh

Por defecto, Zsh no guarda un historial tan cómodo como quisiéramos. Estas opciones hacen que el historial se escriba en disco, tenga un tamaño razonable y se comparta entre terminales.

## 1. Edita `~/.zshrc`

Agrega o ajusta estas líneas:

```bash
HISTFILE=~/.zsh_history
HISTSIZE=10000
SAVEHIST=1000
setopt SHARE_HISTORY
```

## 2. Guarda y recarga la configuración

```bash
source ~/.zshrc
```

Si prefieres, cierra y abre la terminal. A partir de ahí, el historial se conservará entre sesiones y se compartirá con las terminales abiertas.
