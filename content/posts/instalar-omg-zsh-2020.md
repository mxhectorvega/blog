---
title: "Instalar Oh My Zsh en un par de minutos"
date: 2020-10-05T00:09:23-06:00
draft: false
tags: ["linux", "terminal", "zsh", "guia"]
categories: ["guias"]
summary: "El instalador oficial de Oh My Zsh en una línea, más los primeros ajustes en ~/.zshrc."
---
## Una línea y listo

Oh My Zsh sigue siendo la forma más rápida de tener un Zsh decente sin pelearse con el `.zshrc` desde cero. El instalador oficial:

```bash
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

El script te pregunta si quieres cambiar tu shell por defecto a Zsh. Si dices que sí, necesitas tener `zsh` instalado antes (`sudo pacman -S zsh` en Arch).

## Después de instalar

El archivo que vas a editar de ahora en adelante es `~/.zshrc`. Ahí van los plugins y el tema:

```bash
nano ~/.zshrc
```

Y para aplicar cambios sin cerrar la terminal:

```bash
source ~/.zshrc
```

Nota menor: `raw.github.com` redirige a `raw.githubusercontent.com`; el comando funciona igual, pero si algún día falla, cambia el dominio.
