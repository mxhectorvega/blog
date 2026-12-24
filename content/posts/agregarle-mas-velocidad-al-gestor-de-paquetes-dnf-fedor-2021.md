---
title: "Agregarle mas velocidad al gestor de paquetes DNF Fedora 34"
date: 2021-05-16T20:22:26-06:00
draft: true
tags: ["arch", "fedora", "terminal"]
categories: ["guias"]
summary: "AGREGARLE MAS VELOCIDAD AL GESTOR DE PAQUETES DNF FEDORA 34 Escribir lo siguiente en terminal: echo…"
---
Escribir lo siguiente en terminal:

```
echo "fastestmirror=true" | sudo tee --append /etc/dnf/dnf.conf ;
echo "deltarpm=true" | sudo tee --append /etc/dnf/dnf.conf
echo "max_parallel_downloads=10" | sudo tee --append /etc/dnf/dnf.conf
```

Comprobar que este lo anterior escrito en las ultimas lineas del archivo:
`cat /etc/dnf/dnf.conf`
