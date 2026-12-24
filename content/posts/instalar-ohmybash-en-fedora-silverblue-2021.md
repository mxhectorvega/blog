---
title: "Instalar ohmybash en Fedora silverblue"
date: 2021-03-20T16:56:58-06:00
draft: true
tags: ["arch", "fedora", "terminal", "git"]
categories: ["guias"]
summary: "INSTALAR OHMYBASH EN FEDORA SILVERBLUE 1. Abrir una terminal: sh -c \"$(curl -fsSL…"
---
1. Abrir una terminal:

```
sh -c "$(curl -fsSL https://raw.github.com/ohmybash/oh-my-bash/master/tools/install.sh)"
```

2. Cerrar y abrir de nuevo para ver los cambios

3. En caso de querer cambiar el tema, podes hacerlo editando el archivo ~/.bashrc  en la linea numero 6 ejemplo:

```
OSH_THEME="random" 
```

cambiando random por cualquiera de su elección.

**NOTA:** por defecto el tema es "font", coloque "ramdom" para ir probando los temas de manera aleatoria y seleccionar el de su agrado.
