---
title: "Instalar QEMU en Arch Linux 2023"
date: 2025-09-07T15:00:21-06:00
draft: true
tags: ["arch", "terminal", "gnome", "virtualizacion", "redes"]
categories: ["guias"]
summary: "Instalar QEMU en Arch Linux 2023 // Si quieren qemu para todas las arquitecturas + GUI + CLI shell sudo pacman -S…"
---
// Si quieren qemu para todas las arquitecturas + GUI + CLI

```shell
sudo pacman -S qemu-full
```

// Si solo trabajan qemu CLI

```shell
sudo pacman -S qemu-base
```

// Si solo trabajan con sistemas operativos 64 bits

```shell
sudo pacman -S qemu-desktop
```

// Si Instalaron qemu-desktop y quieren trabajar con otras arquitecturas

```shell
sudo pacman -S qemu-emulators-full
```

**QEMU GRAFICO**

Virt-Manager:

```shell
sudo pacman -S libvirt virt-manager
```

GNOME Boxes:

```shell
sudo pacman -S libvirt gnome-boxes
```

// Para conectividad de red, le agrega una IP a su maquina virtual
// Luego pueden hacer conexión de SSH

```shell
sudo pacman -S iptables dnsmasq dmidecode bridge-utils openbsd-netcat
```

Qemu Graphic card

```shell
sudo pacman -S virglrenderer xf86-video-vmware xf86-input-vmmouse
```

// Si quieren que siempre incie el servicio

```shell
sudo systemctl enable --now libvirtd.service
```

// Si quieren que solo funcione temporalmente

```shell
sudo systemctl start libvirtd.service
```

// Si quieren instalar iptables-nft es necesario reiniciar la pc

// Si falla la conexión internet de NAT/DHCP
> Ver lista

```shell
sudo virsh net-list --all
```

> Definir conexión NAT

```shell
sudo virsh net-define /etc/libvirt/qemu/networks/default.xml
```

> Que inicie automatico

```shell
sudo virsh net-autostart default
```

> Activar NAT

```shell
sudo virsh net-start default
```

// Crear una imagen de disco duro de 50GB

```shell
qemu-img create -f qcow2 nombre_disk.qcow2 50G
```

// Iniciar Qemu en Modo BIOS LEGACY

```shell
sudo qemu-system-x86_64 -accel kvm -machine q35 -device intel-iommu -m 8G -cpu host -smp 4 -drive  file="nombre_disk.qcow2",index=0,media=disk,if=virtio,cache=unsafe -rtc base=localtime -drive id=drive_cd1,if=none,snapshot=off,aio=threads,cache=none,media=cdrom,file="blendOS-2023.04.22-x86_64-gnome.iso" -device ide-cd,id=cd1,drive=drive_cd1,bootindex=-1,bus=ide.1,unit=0 -boot menu=on -device virtio-vga-gl -display gtk,gl=on
```

 

// Iniciar Qemu en Modo UEFI

```shell
sudo qemu-system-x86_64 -accel kvm -machine q35 -device intel-iommu -m 8G -cpu host -smp 4 -drive  file="nombre_disk.qcow2",index=0,media=disk,if=virtio,cache=unsafe -rtc base=localtime -drive if=pflash,format=raw,file=/usr/share/edk2-ovmf/x64/OVMF.fd -drive id=drive_cd1,if=none,snapshot=off,aio=threads,cache=none,media=cdrom,file="blendOS-2023.04.22-x86_64-gnome.iso" -device ide-cd,id=cd1,drive=drive_cd1,bootindex=-1,bus=ide.1,unit=0 -boot menu=on -device virtio-vga-gl -display gtk,gl=on
```

 

*-aceel kvm*
Virtualización completa de KVM (Kernel-based Virtual Machine) 

*-machine q35 -device intel-iommu*
Habilitación del soporte IOMMU, para procesadores Intel, **si tienes AMD quita -device intel-iommu**

*-m 8G*
La cantidad de memoria en Gb

*-cpu host -smp 4*
Selecciona tu CPU y la cantidad nucleos quieres compartir

*-drive  file="nombre_disk.qcow2",index=0,media=disk,if=virtio,cache=unsafe*
Define el disco duro cargando los drivers virtio, puedes poner varios discos duros si repites el mismo parametro con diferentes archivos ".qcow2" y cambiando el index=1, index=2

*-rtc base=localtime*
Definir la hora local del sistema

*-drive if=pflash,format=raw,file=/usr/share/edk2-ovmf/x64/OVMF.fd*
Arranque del Firmware para UEFI

*-drive id=drive_cd1,if=none,snapshot=off,aio=threads,cache=none,media=cdrom,file="blendOS-2023.04.22-x86_64-gnome.iso"*
Cargar el CD, puedes poner mas CD usando id=drive_cd2, id=drive_cd3.

*-device ahci,id=achi0*
*-device ide-cd,id=cd1,drive=drive_cd1,bootindex=-1,bus=ide.1,unit=0*
Archivo iso de arranque primero sin presionar ninguna tecla, gracias a bootindex=-1, 
si ya tienes el sistema instalado no agregues este parametro

*-boot menu=on*
menú de inicio activado

*-device virtio-vga-gl -display gtk,gl=on*
Para habilitar la aceleración 3D en el sistema y habilite el contexto opengl en el dispositivo de visualización con -display sdl,gl=on o -display gtk,gl=on en este caso uso gtk, ademas debes tener instalado virglrenderer y los drivers de tu grafica de OpenGL.

FUENTE:
[https://wiki.archlinux.org/title/QEMU](https://wiki.archlinux.org/title/QEMU)
[https://wiki.archlinux.org/title/Libvirt](https://wiki.archlinux.org/title/Libvirt)
