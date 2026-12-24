---
title: "Desactivar SELinux y el firewall en Fedora (solo pruebas)"
date: 2023-09-16T14:29:08-06:00
draft: false
tags: ["fedora", "selinux", "firewall"]
categories: ["guias"]
summary: "Comandos para desactivar firewalld y SELinux en Fedora, pensados únicamente para entornos de testing."
---
## Desactivar el firewall

```bash
sudo systemctl disable firewalld
```

## Desactivar SELinux

Edita el archivo de configuración:

```bash
sudo nano /etc/selinux/config
```

Y cambia el valor de `SELINUX` a `disabled`:

```
SELINUX=disabled
```

**NOTA:** esto es solo para fines específicos de testing.

![Desactivar SELinux y el firewall en Fedora (solo pruebas)](/images/telegram/photo_228@16-09-2023_14-29-08.jpg)
