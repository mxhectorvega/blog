---
title: "Eliminar toolbox aun cuando se esta ejecutando"
date: 2020-11-30T03:25:48-06:00
draft: true
tags: ["notas"]
categories: ["guias"]
summary: "ELIMINAR TOOLBOX AUN CUANDO SE ESTA EJECUTANDO Para ver el nombre o ID de nuestra toolbox: podman ps Eliminarla:…"
---
Para ver el nombre o ID de nuestra toolbox:

```
podman ps
```

Eliminarla:

```
toolbox rm e54e629c5d52
```

Eliminarla si aun esta en ejecucion:

```
toolbox rm --force e54e629c5d52
```

Eliminar mas de una:

```
toolbox rmi e54e629c5d52
```
