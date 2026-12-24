---
title: "Activar el acceso SSH de root en openSUSE Leap Micro"
date: 2024-08-19T22:35:45-06:00
draft: false
tags: ["opensuse", "leap micro", "ssh", "seguridad"]
categories: ["guias"]
summary: "Los dos pasos mínimos para permitir el login de root por SSH en openSUSE Leap Micro editando un archivo de configuración en sshd_config.d."
---
## Editar la configuración de SSH

```bash
vim /etc/ssh/sshd_config.d/auth.conf
```

Y añadir la siguiente línea:

```bash
PermitRootLogin yes
```
