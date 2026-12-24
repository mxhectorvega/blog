---
title: "Instalar Powerlevel10k clonando el repositorio oficial"
date: 2020-10-04T23:23:46-06:00
draft: false
tags: ["zsh", "powerlevel10k", "terminal", "linux"]
categories: ["guias"]
summary: "Clona el repositorio oficial de Powerlevel10k y cárgalo desde ~/.zshrc."
---
## Clona Powerlevel10k

Powerlevel10k es un tema para Zsh que se instala clonando su repositorio.

```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/powerlevel10k
```

## Actívalo en tu `.zshrc`

Agrega la línea que carga el tema:

```bash
echo 'source ~/powerlevel10k/powerlevel10k.zsh-theme' >>! ~/.zshrc
```

## Abre una terminal nueva

Cierra y vuelve a abrir la terminal. La primera vez que cargue Powerlevel10k te hará unas preguntas para configurar la apariencia.
