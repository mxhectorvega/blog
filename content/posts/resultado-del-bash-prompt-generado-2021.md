---
title: "Resultado del Bash prompt generado"
date: 2021-04-27T01:16:08-06:00
draft: true
tags: ["arch", "terminal", "git"]
categories: ["guias"]
summary: "RESULTADO DEL BASH PROMPT GENERADO shell PS1='\\\\e38;5;33m\\\\w \\\\e38;5;166m\\$(git branch 2 /dev/null | sed -e '/^^/d'…"
---
```shell
PS1='\[\e[38;5;33m\]\w \[\e[38;5;166m\]$(git branch 2> /dev/null | sed -e '/^[^*]/d' -e "s/* \(.*\)/\1/")\n\[\e[0m\]\$ '
```

**Si desea agregar la rama git en la linea PROMP de la terminal.**

Dependencia (paquete "git"):

```shell
git branch 2> /dev/null | sed -e '/^[^*]/d' -e "s/* \(.*\)/\1/"
```

Quedando como los siguientes 2 ejemplos:

```shell
PS1='\[\e[38;5;69m\]\u@\H \[\e[38;5;213m\]\w \[\e[38;5;36m\]$(git branch 2> /dev/null | sed -e '/^[^*]/d' -e "s/* \(.*\)/\1/")\n\[\e[0m\]\$ '
```

```shell
PS1='\[\e[38;5;69m\]\w \[\e[38;5;213m\]$(git branch 2> /dev/null | sed -e '/^[^*]/d' -e "s/* \(.*\)/\1/")\n\[\e[0m\]\$ '
```

**Nota:** Esto debe de ir en la ultima linea de nuestro archivo ~/.bashrc

**Fuente:** [code.mendhak.com/simple-bash-prompt-for-developers-ps1-git](code.mendhak.com/simple-bash-prompt-for-developers-ps1-git)

![Resultado del Bash prompt generado](/images/telegram/photo_47@27-04-2021_01-16-08.jpg)
