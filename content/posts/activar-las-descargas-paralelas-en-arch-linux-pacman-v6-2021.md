---
title: "Activar las descargas paralelas en Arch Linux - PACMAN v.6.0.1"
date: 2021-09-30T14:59:19-06:00
draft: true
tags: ["arch"]
categories: ["guias"]
summary: "Activar las Descargas paralelas en Arch Linux - Pacman V.6.0.1 Ejecutamos en editor de texto como administrador:…"
---
Ejecutamos en editor de texto como administrador:
`sudo nano -l /etc/pacman.conf`

Dentro de `[options]` debemos agregar:

`ParallelDownloads = 5`

5 es el numero de descargas 

Podemos agregar otras modificaciones dentro de pacman.conf

```
# Personalizando PACMAN
Color
VerbosePkgLists
ILoveCandy
```
