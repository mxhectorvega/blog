---
title: "Agregar HDD o SSD secundario en GNU Linux"
date: 2020-10-04T23:06:16-06:00
draft: true
tags: ["arch", "terminal"]
categories: ["guias"]
summary: "AGREGAR HDD O SSD SECUNDARIO EN GNU LINUX 1. Sacar listado de discos instalados y sus particiones: shell sudo fdisk…"
---
1. Sacar listado de discos instalados y sus particiones:

```shell
sudo fdisk -l
```

2. Mostrar el UUID de la partición a montar automático

```shell
lsblk -no UUID /dev/sdb
```

3. Mostrará como resultado el UUID copiar y pegar mas adelante:

```
7c68fc70-4e11-49cd-87d4-e407893a02c2
```

4. Crear directorio:

```shell
sudo mkdir -p /media/datos
```

5. Editar archivo fstab con su editor de texto favorito:

```shell
sudo nano /etc/fstab
```

6. Introducir al final de las lineas el siguiente texto: UUID y formato de la partición  NTFS, EXT4, XFAT, VFAT, BRTFS, etc:

```shell
UUID=7c68fc70-4e11-49cd-87d4-e407893a02c2 /media/datos btrfs defaults,nofail 0 2
```

```

```

7. Guardar cambios y reiniciar.

Nota:
A partir de ese reinicio del sistema, el disco dudo se montara automáticamente sin necesidad de tocar nada.
