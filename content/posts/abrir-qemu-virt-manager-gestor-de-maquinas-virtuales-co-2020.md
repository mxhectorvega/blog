---
title: "Abrir QEMU virt-manager (gestor de maquinas virtuales) con privilegios de super usuario"
date: 2020-10-04T23:15:05-06:00
draft: true
tags: ["arch", "terminal", "virtualizacion"]
categories: ["guias"]
summary: "ABRIR QEMU VIRT-MANAGER (GESTOR DE MAQUINAS VIRTUALES) CON PRIVILEGIOS DE SUPER USUARIO 1. Edite el archivo: shell…"
---
1. Edite el archivo: 

```shell
sudo vim /etc/libvirt/libvirtd.conf
```

2. Descomente las lineas 85 y 98:

```lua
unix_sock_group = "libvirt"
unix_sock_rw_perms = "0770"
```

3.  Agregar su usuario al grupo libvirt

```shell
sudo usermod -a -G libvirt $(whoami)
```

```
newgrp libvirt
```

4. Reinicie el servicio:

```shell
sudo systemctl restart libvirtd.service
```
