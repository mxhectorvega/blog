---
title: "Instalar Powerlevel10k desde AUR con yay"
date: 2020-10-04T23:25:09-06:00
draft: false
tags: ["arch", "aur", "zsh", "powerlevel10k"]
categories: ["guias"]
summary: "Instala Powerlevel10k desde AUR con yay y carga el tema en Zsh."
---
## Instalación desde AUR

Si usas Arch Linux y ya tienes un helper de AUR como `yay`, puedes instalar Powerlevel10k desde el paquete `zsh-theme-powerlevel10k-git`.

```bash
yay -S --noconfirm zsh-theme-powerlevel10k-git
```

## Carga el tema en Zsh

Agrega la ruta del tema a tu `~/.zshrc`:

```bash
echo 'source /usr/share/zsh-theme-powerlevel10k/powerlevel10k.zsh-theme' >>! ~/.zshrc
```

## Reinicia la terminal

Cierra y abre una terminal nueva para que Powerlevel10k se cargue y puedas configurarlo.
