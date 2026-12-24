---
title: "Instalar decoraciones de terminal power level 10k, clonando el repositorio de la fuente"
date: 2020-10-04T23:23:46-06:00
draft: true
tags: ["arch", "terminal", "git"]
categories: ["guias"]
summary: "INSTALAR DECORACIONES DE TERMINAL POWER LEVEL 10K, CLONANDO EL REPOSITORIO DE LA FUENTE 1. Clonar repositorio…"
---
1. Clonar repositorio oficial polwer level 10k

```
git clone --depth=1 https://github.com/romkatv/
```

2. Copiar archivos y agregar configuraciones

```
powerlevel10k.git ~/powerlevel10k
echo 'source ~/powerlevel10k/powerlevel10k.zsh-theme' >>! ~/.zshrc
```

3. Cerrar y abrir la terminal para comenzar a configurar.
