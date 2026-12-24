---
title: "Personalizar el prompt de Zsh en Linux"
date: 2020-10-12T00:21:34-06:00
draft: false
tags: ["zsh", "shell", "linux", "prompt"]
categories: ["guias"]
summary: "Cómo dejar un prompt de Zsh corto, con la ruta abreviada y una marca distinta cuando eres root."
---
El prompt por defecto de Zsh en la mayoría de las distros es largo y repetitivo:

```bash
[nombredeusuario@nombredeequipo]
[root@nombredeequipo]
```

Yo lo prefiero corto, mostrando solo la ruta y una marca cuando soy root:

```bash
[ ~ ]
[ ~ ] root:
```

## Cómo cambiarlo

Edita `~/.zshrc` (y también `/root/.zshrc` si quieres el mismo prompt como root) y agrega al final:

```bash
PS1="${PR_GREEN}[ %(!.${PR_WHITE}%2c.${PR_WHITE}%2c)${PR_GREEN} ]%(!.${PR_WHITE} root:.) "
```

Un poco de magia de Zsh para entenderlo:

- `%2c` muestra solo los dos últimos componentes de la ruta actual.
- `%(!.texto_para_root.texto_para_el_resto)` es un condicional: si eres root usa lo primero, si no, lo segundo.

Puedes cambiar el diseño y meter iconos o caracteres especiales a tu gusto.

Nota: las variables `PR_GREEN` y `PR_WHITE` no vienen definidas en todas las configuraciones de Zsh. Si al recargar no ves colores, defínelas tú mismo en el `.zshrc` o sustituye por escapes ANSI.
