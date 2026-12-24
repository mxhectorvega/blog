---
title: "Cambiar de color los folders (carpetas) del paquete de iconos Papirus"
date: 2022-01-07T11:28:05-06:00
draft: true
tags: ["git"]
categories: ["guias"]
summary: "Cambiar de color los folders (carpetas) del paquete de iconos Papirus 1. Clona mi colección de temas git clone…"
---
1. Clona mi colección de temas

```
git clone https://github.com/mxhectorvega/temas
```

2. Copia el directorio en ~/.icons

```
cp -R temas/.icons ~/.icons
```

3. ejecuta para cambiar el color:

```
sh .icons/papirus-folders -C yellow --theme Papirus-Dark
```

**NOTA:** para consultar los colores disponibles escribe:

```
sh .icons/papirus-folders -l --theme Papirus-Dark
```
