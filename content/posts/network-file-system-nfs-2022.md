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

## NFS en el homelab hoy (2026)

NFS es lo que usa el homelab para compartir discos entre nodos. No es curl con esteroides: es el protocolo que hace que `/mnt/jellyfin` en el CT201 se sienta como un disco local.

Lo que tengo montado:

```text
Servidor               Ruta                    Clientes
alpha (10.0.0.x)      /Barracuda/Jellyfin     10.0.0.0/24 rw  (ZFS sharenfs)
CT200 (10.0.0.x)      /home                   10.0.0.0/24 rw sync (/etc/exports)
CT201 (10.0.0.x)      /home                   10.0.0.0/24 rw sync (/etc/exports)

Cliente   Origen                          Destino            Protocolo
CT201     10.0.0.x:/Barracuda/Jellyfin   /mnt/jellyfin      NFSv4.2
CT201     10.0.0.x:/home                 /mnt/nodo-a-home   NFSv4.2
Omarchy   10.0.0.x:/home                 /mnt/lxc200_home   NFSv4.2
Omarchy   10.0.0.x:/home                 /mnt/lxc201_home   NFSv4.2
```

Trampa documentada: la exportación de `/Barracuda/Jellyfin` se hace con la propiedad **`sharenfs` de ZFS**, así que **no aparece en `/etc/exports`**. Quien audite mirando solo ese archivo va a concluir que no hay exportaciones. Hay que revisar:

```bash
zfs get sharenfs                 # la exportación de ZFS
exportfs -v                      # lo que el kernel está exportando de verdad
showmount -e 10.0.0.x           # lo que el cliente ve
```

Y una nota de nomenclatura: `/mnt/nodo-a-home` es un nombre de directorio real dentro de CT201, no un resto del esquema viejo; no se renombra porque los compose ya lo referencian.

*Actualizado (2026): agregado el montaje real del homelab y la trampa de `sharenfs`.*
