---
title: "Contar y buscar paquetes RPM instalados"
date: 2024-08-20T17:36:12-06:00
draft: false
tags: ["rpm", "linux", "opensuse", "terminal"]
categories: ["guias"]
summary: "Dos comandos rápidos con rpm -qa para saber cuántos paquetes tienes instalados y para buscar uno en específico."
---
## Contar los paquetes instalados

Para saber cuántos paquetes RPM tienes en el sistema:

```bash
rpm -qa | wc -l
```

`rpm -qa` lista todos los paquetes y `wc -l` cuenta las líneas, que es lo mismo que contar los paquetes.

## Buscar un paquete en específico

La misma lista sirve para filtrar con `grep`:

```bash
rpm -qa | grep "nano"
```

Así confirmas si algo está instalado o qué versión traes. Funciona igual en openSUSE, Fedora, RHEL y cualquier distro que use RPM.
