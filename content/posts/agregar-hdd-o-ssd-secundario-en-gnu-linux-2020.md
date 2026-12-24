---
title: "Cómo agregar un HDD o SSD secundario en GNU/Linux"
date: 2020-10-04T23:06:16-06:00
draft: false
tags: ["linux", "almacenamiento", "fstab", "discos"]
categories: ["guias"]
summary: "Pasos para montar automáticamente un disco secundario editando /etc/fstab."
---
## Agregar un disco secundario

Cuando instalas un segundo disco (HDD o SSD) en GNU/Linux, lo normal es que no se monte solo. Estos son los pasos que sigo para dejarlo montado automáticamente.

### 1. Ver los discos y sus particiones

```bash
sudo fdisk -l
```

### 2. Obtener el UUID de la partición

```bash
lsblk -no UUID /dev/sdb
```

### 3. Copiar el UUID

El comando anterior devuelve algo como:

```
7c68fc70-4e11-49cd-87d4-e407893a02c2
```

### 4. Crear el punto de montaje

```bash
sudo mkdir -p /media/datos
```

### 5. Editar /etc/fstab

```bash
sudo nano /etc/fstab
```

### 6. Agregar la línea al final

Con el UUID y el formato de la partición (NTFS, ext4, exFAT, vfat, btrfs, etc.):

```bash
UUID=7c68fc70-4e11-49cd-87d4-e407893a02c2 /media/datos btrfs defaults,nofail 0 2
```

### 7. Guardar y reiniciar

**Nota:** a partir de ese reinicio, el disco se montará automáticamente sin que tengas que hacer nada más.
