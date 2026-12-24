---
title: "Instalar oh-my-bash en Fedora Silverblue"
date: 2021-03-20T16:56:58-06:00
draft: false
tags: ["fedora", "terminal", "bash", "silverblue"]
categories: ["guias"]
summary: "Guía rápida para instalar oh-my-bash en Fedora Silverblue y cambiar el tema de la terminal editando ~/.bashrc."
---
## Instalar oh-my-bash en Fedora Silverblue

Si quieres darle vida a tu terminal sin complicarte demasiado, oh-my-bash es una opción muy sencilla. Estos son los pasos que seguí.

### 1. Instalación

Abre una terminal y ejecuta:

bash
sh -c "$(curl -fsSL https://raw.github.com/ohmybash/oh-my-bash/master/tools/install.sh)"


### 2. Reinicia la terminal

Cierra y vuelve a abrir la terminal para que se apliquen los cambios.

### 3. Cambiar el tema

Si quieres probar otro tema, edita el archivo `~/.bashrc` y busca la línea 6:

bash
OSH_THEME="random"


Cambia `random` por el tema que prefieras.

**Nota:** por defecto el tema es `font`. Yo puse `random` para ir probando temas al azar hasta encontrar uno que me gustara.

*Actualizado (2026): Fedora Silverblue sigue existiendo, ahora bajo el paraguas de los Fedora Atomic Desktops. El comando de instalación de oh-my-bash continúa vigente; si algo falla, revisa la documentación oficial en github.com/ohmybash/oh-my-bash.*
