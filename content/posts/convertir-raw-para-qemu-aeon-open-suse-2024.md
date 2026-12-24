---
title: "Convertir una imagen .raw a qcow2 para QEMU en Aeon"
date: 2024-08-19T22:37:59-06:00
draft: false
tags: ["qemu", "aeon", "opensuse", "virtualizacion"]
categories: ["guias"]
summary: "Cómo descomprimir la imagen .raw.xz del instalador de Aeon y convertirla a qcow2 para arrancarla en QEMU."
---
## Descomprimir la imagen

El instalador de Aeon se distribuye como un archivo `.raw.xz`, así que lo primero es descomprimirlo:

```bash
xz -d Aeon-Installer.x86_64.raw.xz
```

Al terminar tendrás el archivo `Aeon-Installer.x86_64.raw` en la misma carpeta. Ojo: `xz -d` borra el `.xz` original; si lo quieres conservar, usa `xz -dk`.

## Convertir a qcow2

QEMU se lleva mucho mejor con qcow2: el archivo crece bajo demanda y puedes usar snapshots. La conversión es directa:

```bash
qemu-img convert -f raw Aeon-Installer.x86_64.raw -O qcow2 Aeon-Installer.qcow2
```

Ya con el `.qcow2` puedes crear la máquina en virt-manager y apuntarla a ese disco.
