---
title: "Crear un toolbox en Fedora Silverblue"
date: 2020-11-30T03:25:47-06:00
draft: false
tags: ["fedora", "silverblue", "toolbox", "linux"]
categories: ["guias"]
summary: "Guía breve para crear y entrar a un toolbox en Fedora Silverblue usando DNF sin afectar el sistema inmutable."
---
Toolbox sirve para crear un contenedor donde usar DNF como de costumbre, sin tocar el sistema inmutable. Ahí puedes instalar software a gusto y, si quieres, copiar los lanzadores .desktop al sistema base para experimentar o desarrollar.

## Crear el toolbox

Abre una terminal y ejecuta:

```bash
toolbox create
```

## Entrar al toolbox

```bash
toolbox enter
```

![Crear un toolbox en Fedora Silverblue](/images/telegram/photo_8@30-11-2020_03-25-47.jpg)
