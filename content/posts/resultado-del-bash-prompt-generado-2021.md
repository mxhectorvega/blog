---
title: "Resultado del prompt de Bash generado"
date: 2021-04-27T01:16:08-06:00
draft: false
tags: ["bash", "terminal", "prompt", "git"]
categories: ["guias"]
summary: "El PS1 que salió del generador, con la rama de git integrada, y dos variantes listas para pegar en ~/.bashrc."
---
## El prompt que generé

Así quedó mi `PS1` después de pasar por el generador: la ruta en azul, la rama de git en naranja y un salto de línea antes del símbolo del sistema.

```bash
PS1='\[\e[38;5;33m\]\w \[\e[38;5;166m\]$(git branch 2> /dev/null | sed -e '/^[^*]/d' -e "s/* \(.*\)/\1/")\n\[\e[0m\]\$ '
```

### Cómo agregar la rama de git al prompt

La parte que muestra la rama depende del paquete `git`:

```bash
git branch 2> /dev/null | sed -e '/^[^*]/d' -e "s/* \(.*\)/\1/"
```

Con eso puedes armar variantes como estas dos:

```bash
PS1='\[\e[38;5;69m\]\u@\H \[\e[38;5;213m\]\w \[\e[38;5;36m\]$(git branch 2> /dev/null | sed -e '/^[^*]/d' -e "s/* \(.*\)/\1/")\n\[\e[0m\]\$ '
```

```bash
PS1='\[\e[38;5;69m\]\w \[\e[38;5;213m\]$(git branch 2> /dev/null | sed -e '/^[^*]/d' -e "s/* \(.*\)/\1/")\n\[\e[0m\]\$ '
```

**Nota:** esto va en la última línea de tu archivo `~/.bashrc`.

**Fuente:** [code.mendhak.com/simple-bash-prompt-for-developers-ps1-git](https://code.mendhak.com/simple-bash-prompt-for-developers-ps1-git)

*Actualizado (2026): el truco con `sed` sigue funcionando, pero hoy es más limpio usar `git symbolic-ref --short HEAD 2>/dev/null` o directamente `__git_ps1` (viene con el autocompletado de git), que además maneja estados como rebase en curso o detached HEAD.*

![Resultado del prompt de Bash generado](/images/telegram/photo_47@27-04-2021_01-16-08.jpg)
