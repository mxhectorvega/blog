---
title: "Agregar un repositorio de contenedores Docker o Podman en el host registro"
date: 2023-04-15T15:54:10-06:00
draft: false
tags: ["docker", "podman", "containers", "linux"]
categories: ["guias"]
summary: "Cómo configurar los registries de búsqueda de containers para que Podman y compañía resuelvan imágenes sin calificar usando Docker Hub."
---
El archivo de configuración de registries de containers define qué registros se consultan cuando usas un nombre de imagen sin calificar (por ejemplo `nginx` en lugar de `docker.io/library/nginx`).

Edita el archivo:

```bash
sudo nano /etc/containers/registries.conf
```

Agrega al final la lista de registros de búsqueda:

```bash
unqualified-search-registries = ["docker.io"]
```

Con esto Podman (y cualquier herramienta basada en containers/image) buscará las imágenes sin calificar en Docker Hub.

*Actualizado (2026): el formato antiguo `[registries.search]` con `registries = [...]` está deprecado desde containers/image 5.0; ahora se usa `unqualified-search-registries`.*
