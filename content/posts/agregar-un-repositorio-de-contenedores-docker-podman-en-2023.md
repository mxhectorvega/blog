---
title: "Agregar un repositorio de contenedores DOCKER / podman en el host registro"
date: 2023-04-15T15:54:10-06:00
draft: true
tags: ["arch", "homelab"]
categories: ["guias"]
summary: "AGREGAR UN REPOSITORIO DE CONTENEDORES DOCKER / PODMAN EN EL HOST REGISTRO Edite el archivo: sudo nano…"
---
Edite el archivo:

```
sudo nano /etc/containers/registries.conf
```

Agregue al final las siguientes lineas:

```
[registries.search]
registries = ['docker.io']
```
