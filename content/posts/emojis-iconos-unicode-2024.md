---
title: "Emojis iconos unicode"
date: 2024-01-05T21:18:52-06:00
draft: true
tags: ["terminal"]
categories: ["guias"]
summary: "emojis iconos unicode Script para visualizar en la terminal todos los emojis soportados: bash !/bin/bash Crear un…"
---
Script para visualizar en la terminal todos los emojis soportados:

```bash
#!/bin/bash

# Crear un arreglo con los caracteres hexadecimales.
hex_array=(0 1 2 3 4 5 6 7 8 9 a b c d e f)

# Recorrer desde 0000 hasta ffff
for value1 in "${hex_array[@]}"; do
  for value2 in "${hex_array[@]}"; do
    for value3 in "${hex_array[@]}"; do
      for value4 in "${hex_array[@]}"; do
        values="$value1$value2$value3$value4"
        emoji=$(echo -e "\u$values")
        if [ emoji != "" ]; then
                printf " $emoji $values"
        fi
      done
    done
  done
done
```
