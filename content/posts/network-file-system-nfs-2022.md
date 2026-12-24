---
title: "Network file system (NFS)"
date: 2022-11-05T19:10:46-06:00
draft: true
tags: ["arch", "debian", "redes", "homelab"]
categories: ["guias"]
summary: "Network File System (NFS) El protocolo de transferencia de archivos mas rápido que he conocido. Instalacion de…"
---
*El protocolo de transferencia de archivos mas rápido que he conocido*.

Instalacion de Debian (server):
Instalación del paquete

```
sudo apt install nfs-kernel-server
```

Activación del servicio

```
sudo systemctl enable --now nfs-server
```

Editar el archivo para compartir el directorio

```
sudo nano /etc/exports
/<directorio a compartir>     <IP_del_server>/24(rw,sync,no_subtree_check)
```

Luego cargue la configuración:

```
sudo exportfs -arv
```

Instalación en Arch (cliente):
Instalar el paquete

```
sudo pacman -S nfs-utils
```

Montar los archivos en un directorio:

```
sudo mkdir -p /<directorio_donde_se_montaran_los_archivos>
```

Montar archivos:

```
sudo mount -t nfs4 <ip_del_server>:/<directorio_remoto> /<directorio_donde_se_montara>
```

PD. en algunos SO como RedHat o clonicas, hay que configurar el Firewall

```
sudo firewall-cmd --permanent --add-port=2049/tcp

sudo firewall-cmd reload
```

![Network file system (NFS)](/images/telegram/photo_197@05-11-2022_19-10-46.jpg)
