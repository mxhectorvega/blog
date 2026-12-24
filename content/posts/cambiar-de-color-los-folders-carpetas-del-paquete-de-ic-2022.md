---
title: "Cómo cambiar el color de las carpetas en Papirus"
date: 2022-01-07T11:28:05-06:00
draft: false
tags: ["papirus", "iconos", "personalización", "linux"]
categories: ["guias"]
summary: "Aprende a personalizar el color de las carpetas del tema de iconos Papirus usando un script y mi colección de temas."
---
## Paso 1: Clona el repositorio de temas

Primero, clona mi colección de temas desde GitHub:

```bash
git clone https://github.com/mxhectorvega/temas
```

## Paso 2: Copia los iconos a tu carpeta personal

Luego, copia el directorio de iconos a tu carpeta ~/.icons:

```bash
cp -R temas/.icons ~/.icons
```

## Paso 3: Cambia el color de las carpetas

Ahora, ejecuta el script para cambiar el color. Por ejemplo, para ponerlas amarillas:

```bash
sh .icons/papirus-folders -C yellow --theme Papirus-Dark
```

**Nota:** Si quieres ver todos los colores disponibles, usa:

```bash
sh .icons/papirus-folders -l --theme Papirus-Dark
```
