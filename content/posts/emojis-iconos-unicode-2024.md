---
title: "Ver todos los emojis que soporta tu terminal"
date: 2024-01-05T21:18:52-06:00
draft: false
tags: ["bash", "terminal", "unicode", "emojis", "script"]
categories: ["guias"]
summary: "Un script en bash para listar en la terminal todos los emojis e iconos Unicode, con la corrección de un bug de comparación."
---
## Ver todos los emojis que soporta tu terminal

Este script recorre los planos básicos de Unicode y va imprimiendo cada carácter junto a su código, para saber de un vistazo qué emojis e iconos puede mostrar tu terminal.

```bash
#!/bin/bash

# Recorrer desde 0000 hasta ffff
for value in $(seq 0 65535); do
  hex=$(printf '%04x' "$value")
  char=$(printf '%b' "\u$hex")
  if [ -n "$char" ]; then
    printf '%s U+%s\n' "$char" "$hex"
  fi
done
```

La versión original usaba cuatro bucles anidados sobre un arreglo hexadecimal y comprobaba `[ emoji != "" ]`, que en realidad siempre da verdadero porque compara las cadenas literales "emoji" y "". Con `[ -n "$char" ]` la comprobación sí funciona.

Si prefieres no pelearte con el script, herramientas como `uni` consultan la base de datos Unicode desde la línea de comandos:

```bash
uni emoji
```
