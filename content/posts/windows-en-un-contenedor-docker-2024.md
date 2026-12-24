---
title: "Windows en un contenedor Docker"
date: 2024-02-29T16:59:38-06:00
draft: false
tags: ["docker", "windows", "virtualizacion", "selfhosted"]
categories: ["guias"]
summary: "Cómo levantar una instalación completa de Windows dentro de un contenedor Docker con dockur/windows, ajustando versión, RAM, CPU y disco desde un compose."
---
Se puede tener un Windows completo corriendo dentro de un contenedor Docker gracias a [dockur/windows](https://github.com/dockur/windows). Basta con un `docker-compose.yml` como este:

```yaml
services:
  windows:
    image: dockurr/windows
    container_name: windows
    environment:
      VERSION: "win11"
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

**Nota:** puedes agregar variables de entorno para elegir la versión del sistema (de XP a 11), la RAM, el disco duro, la configuración de red, etc.

**Nota:** para acceder a Windows abre tu navegador e ingresa a http://localhost:8006

**Fuente:** https://github.com/dockur/windows

*Actualizado (2026): cambié `VERSION` de `win10` a `win11`, porque Windows 10 dejó de recibir soporte en octubre de 2025. El proyecto dockur/windows sigue activo y la imagen se actualiza sola.*

![Windows en un contenedor Docker](/images/telegram/photo_243@29-02-2024_16-59-38.jpg)
