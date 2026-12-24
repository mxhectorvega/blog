---
title: "Personalizar prompt Zsh en Linux"
date: 2020-10-12T00:21:34-06:00
draft: true
tags: ["arch", "terminal"]
categories: ["guias"]
summary: "PERSONALIZAR PROMPT ZSH EN LINUX: Ejemplo: nombredeusuario@nombredeequipo root@nombredeequipo Cambiarlo por: ~ ~…"
---
Ejemplo:

```
[nombredeusuario@nombredeequipo]
[root@nombredeequipo]
```

Cambiarlo por:

```
[ ~ ] 
[ ~ ] root:
```

1. editar el archivo ~/.zshrc y /root/.zshrc agregar en la ultima linea:

```
PS1="${PR_GREEN}[ %(!.${PR_WHITE}%2c.${PR_WHITE}%2c)${PR_GREEN} ]%(!.${PR_WHITE} root:.) "
```

Nota:  puede cambiar el diseño colocando iconos o caracteres especiales.
