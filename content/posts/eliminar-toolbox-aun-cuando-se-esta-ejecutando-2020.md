---
title: "Eliminar un Toolbox aunque esté en ejecución"
date: 2020-11-30T03:25:48-06:00
draft: false
tags: ["fedora", "silverblue", "toolbox", "podman"]
categories: ["guias"]
summary: "Comandos para ver, borrar y forzar el borrado de contenedores de Toolbox desde la terminal."
---
## Ver los contenedores

```bash
podman ps
```

Si quieres ver también los que están detenidos:

```bash
podman ps -a
```

## Eliminar uno

```bash
toolbox rm e54e629c5d52
```

## Eliminar uno que sigue en ejecución

```bash
toolbox rm --force e54e629c5d52
```

## Eliminar varios

```bash
toolbox rmi e54e629c5d52
```
