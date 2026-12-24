---
title: "Network file system (NFS): compartir archivos entre Debian y Arch"
date: 2022-11-05T19:10:46-06:00
draft: false
tags: ["linux", "nfs", "debian", "arch", "red"]
categories: ["guias"]
summary: "Cómo compartir un directorio por NFS desde un servidor Debian y montarlo en un cliente Arch, con nota sobre el firewall."
---
*El protocolo de transferencia de archivos más rápido que he conocido.*

## Servidor (Debian)

Instalación del paquete:

```bash
sudo apt install nfs-kernel-server
```

Activación del servicio:

```bash
sudo systemctl enable --now nfs-server
```

Editar el archivo para compartir el directorio:

```bash
sudo nano /etc/exports
```

Dentro del archivo va la línea del directorio que queremos compartir:

```
/<directorio a compartir>     <red_del_servidor>/24(rw,sync,no_subtree_check)
```

Luego cargamos la configuración:

```bash
sudo exportfs -arv
```

## Cliente (Arch)

Instalar el paquete:

```bash
sudo pacman -S nfs-utils
```

Crear el directorio donde se montarán los archivos:

```bash
sudo mkdir -p /<directorio_donde_se_montaran_los_archivos>
```

Montar los archivos:

```bash
sudo mount -t nfs4 <ip_del_server>:/<directorio_remoto> /<directorio_donde_se_montara>
```

PD: en algunos SO como RedHat o sus clones hay que abrir el puerto en el firewall:

```bash
sudo firewall-cmd --permanent --add-port=2049/tcp
sudo firewall-cmd --reload
```

![Network file system (NFS): compartir archivos entre Debian y Arch](/images/telegram/photo_197@05-11-2022_19-10-46.jpg)
