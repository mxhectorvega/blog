---
title: "Configurar menú desplegable en Thunar para abrir una terminal o shell en el directorio"
date: 2022-01-07T01:35:24-06:00
draft: true
tags: ["terminal"]
categories: ["guias"]
summary: "Configurar menú desplegable en \"Thunar\" para abrir una terminal o shell en el directorio actual 1. Abrir el menu…"
---
1. Abrir el menu "acciones personalizadas"
2. Editar el ya establecido "abrir una terminal aqui
3. Reemplazar todo el texto por el siguiente:

```
sh -c 'cd %f;kitty'
```
