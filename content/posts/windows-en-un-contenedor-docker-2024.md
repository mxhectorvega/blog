---
title: "Windows en un contenedor DOCKER."
date: 2024-02-29T16:59:38-06:00
draft: true
tags: ["virtualizacion", "redes", "windows", "git", "homelab"]
categories: ["guias"]
summary: "WINDOWS EN UN CONTENEDOR DOCKER. A través dedocker-compose.yml services: windows: image: dockurr/windows…"
---
A través `dedocker-compose.yml`

```
services:
  windows:
    image: dockurr/windows
    container_name: windows
    environment:
      VERSION: "win10"
      RAM_SIZE: "8G"
      CPU_CORES: "8"
      DISK_SIZE: "40G"
    devices:
      - /dev/kvm
    volumes:
      - ~/.win:/storage
    cap_add:
      - NET_ADMIN
    ports:
      - 8006:8006
#      - 3389:3389/tcp
#      - 3389:3389/udp
    stop_grace_period: 2m
    restart: on-failure
```

**Nota:** puede agregar variables de entorno que asignan la versión de sistema (desde XP a 11), el uso de ram, disco duro, config de la red, etc ect.

**Nota:** Para acceder a windows, abre tu navegador e ingresa a la dirección http://localhost:8006

**Fuente:** [github.com/dockur/windows](github.com/dockur/windows)

![Windows en un contenedor DOCKER.](/images/telegram/photo_243@29-02-2024_16-59-38.jpg)
