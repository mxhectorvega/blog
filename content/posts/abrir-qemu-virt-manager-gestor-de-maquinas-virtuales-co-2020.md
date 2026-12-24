---
title: "Abrir virt-manager con permisos de libvirt sin usar sudo"
date: 2020-10-04T23:15:05-06:00
draft: false
tags: ["qemu", "virt-manager", "libvirt", "linux"]
categories: ["guias"]
summary: "Configura el grupo libvirt y el socket para que virt-manager conecte sin lanzarlo como root."
---
## Configura libvirt para tu usuario

La idea es que virt-manager pueda hablar con libvirt sin que tengas que lanzarlo como root. Para eso, tu usuario debe pertenecer al grupo `libvirt` y el socket debe permitir lectura/escritura a ese grupo.

## 1. Edita la configuración de libvirt

```bash
sudo vim /etc/libvirt/libvirtd.conf
```

Busca y descomenta estas dos líneas:

```conf
unix_sock_group = "libvirt"
unix_sock_rw_perms = "0770"
```

## 2. Agrega tu usuario al grupo

```bash
sudo usermod -a -G libvirt $(whoami)
```

Para que el cambio surta efecto en la sesión actual:

```bash
newgrp libvirt
```

También puedes cerrar sesión y volver a entrar.

## 3. Reinicia el servicio

```bash
sudo systemctl restart libvirtd.service
```

Con eso, virt-manager debería conectar sin pedir privilegios de superusuario. Si tu distro usa los daemons modulares de libvirt, revisa el nombre del servicio (por ejemplo, `virtqemud.socket`) antes de reiniciar.
