---
title: "Instalar QEMU y libvirt en Arch Linux: paquetes, red y arranque"
date: 2025-09-07T15:00:21-06:00
draft: false
tags: ["arch linux", "qemu", "virtualización", "libvirt"]
categories: ["guias"]
summary: "Guía de instalación de QEMU y libvirt en Arch: paquetes, red NAT, aceleración gráfica y arranque BIOS/UEFI."
---
QEMU es mi navaja suiza para probar sistemas sin arriesgar la instalación principal. La gracia está en instalar solo lo que necesitas: no es lo mismo querer emular ARM que levantar una VM x86_64 con interfaz gráfica.

## Elige el paquete según lo que vayas a hacer

Si quieres QEMU para todas las arquitecturas, con GUI y CLI:

```bash
sudo pacman -S qemu-full
```

Si solo usas la línea de comandos:

```bash
sudo pacman -S qemu-base
```

Si solo trabajas con sistemas operativos de 64 bits:

```bash
sudo pacman -S qemu-desktop
```

Y si instalaste `qemu-desktop` y después te hicieron falta otras arquitecturas:

```bash
sudo pacman -S qemu-emulators-full
```

## Interfaz gráfica

Virt-Manager:

```bash
sudo pacman -S libvirt virt-manager
```

GNOME Boxes:

```bash
sudo pacman -S libvirt gnome-boxes
```

## Red: NAT, DHCP y SSH a la VM

```bash
sudo pacman -S iptables dnsmasq dmidecode openbsd-netcat
```

Con esto libvirt puede asignarle una IP a la máquina virtual y desde ahí conectarte por SSH.

Ojo con `bridge-utils`: ya no está en los repos oficiales de Arch. Si necesitas crear bridges, el comando `bridge` viene dentro de `iproute2`, que ya tienes instalado.

## Aceleración gráfica

```bash
sudo pacman -S virglrenderer xf86-video-vmware xf86-input-vmmouse
```

`virglrenderer` es lo que necesitas para la aceleración 3D con `virtio-vga-gl`. Los otros dos son drivers de invitado pensados para VMware; si solo usas QEMU, con `virglrenderer` y los drivers OpenGL de tu tarjeta vas bien.

## Servicio libvirt

Si quieres que arranque siempre:

```bash
sudo systemctl enable --now libvirtd.service
```

Si solo lo quieres de forma temporal:

```bash
sudo systemctl start libvirtd.service
```

Si instalas `iptables-nft` es necesario reiniciar el equipo.

## Si falla la conexión de red NAT/DHCP

Ver la lista de redes:

```bash
sudo virsh net-list --all
```

Definir la red NAT:

```bash
sudo virsh net-define /etc/libvirt/qemu/networks/default.xml
```

Que arranque automáticamente:

```bash
sudo virsh net-autostart default
```

Activarla:

```bash
sudo virsh net-start default
```

## Crear el disco duro virtual

```bash
qemu-img create -f qcow2 nombre_disk.qcow2 50G
```

## Arrancar QEMU en modo BIOS legacy

```bash
sudo qemu-system-x86_64 -accel kvm -machine q35 -device intel-iommu -m 8G -cpu host -smp 4 -drive  file="nombre_disk.qcow2",index=0,media=disk,if=virtio,cache=unsafe -rtc base=localtime -drive id=drive_cd1,if=none,snapshot=off,aio=threads,cache=none,media=cdrom,file="blendOS-2023.04.22-x86_64-gnome.iso" -device ide-cd,id=cd1,drive=drive_cd1,bootindex=-1,bus=ide.1,unit=0 -boot menu=on -device virtio-vga-gl -display gtk,gl=on
```

## Arrancar QEMU en modo UEFI

```bash
sudo qemu-system-x86_64 -accel kvm -machine q35 -device intel-iommu -m 8G -cpu host -smp 4 -drive  file="nombre_disk.qcow2",index=0,media=disk,if=virtio,cache=unsafe -rtc base=localtime -drive if=pflash,format=raw,file=/usr/share/edk2-ovmf/x64/OVMF.fd -drive id=drive_cd1,if=none,snapshot=off,aio=threads,cache=none,media=cdrom,file="blendOS-2023.04.22-x86_64-gnome.iso" -device ide-cd,id=cd1,drive=drive_cd1,bootindex=-1,bus=ide.1,unit=0 -boot menu=on -device virtio-vga-gl -display gtk,gl=on
```

## Qué significa cada parámetro

- **-accel kvm**: virtualización completa con KVM (Kernel-based Virtual Machine).
- **-machine q35 -device intel-iommu**: habilita el soporte IOMMU. Si tienes AMD, quita `-device intel-iommu`.
- **-m 8G**: cantidad de memoria asignada, en GB.
- **-cpu host -smp 4**: expone tu CPU real y define cuántos núcleos compartes.
- **-drive file="nombre_disk.qcow2",index=0,media=disk,if=virtio,cache=unsafe**: define el disco cargando los drivers virtio. Puedes añadir más discos repitiendo el parámetro con otro archivo `.qcow2` y cambiando `index=1`, `index=2`, etc.
- **-rtc base=localtime**: define la hora local del sistema.
- **-drive if=pflash,format=raw,file=/usr/share/edk2-ovmf/x64/OVMF.fd**: arranque del firmware UEFI.
- **-drive id=drive_cd1,if=none,snapshot=off,aio=threads,cache=none,media=cdrom,file="...iso"**: carga el CD. Puedes añadir más con `id=drive_cd2`, `id=drive_cd3`.
- **-device ide-cd,id=cd1,drive=drive_cd1,bootindex=-1,bus=ide.1,unit=0**: arranca el ISO sin tener que pulsar ninguna tecla, gracias a `bootindex=-1`. Si ya tienes el sistema instalado, no agregues este parámetro.
- **-boot menu=on**: menú de arranque activado.
- **-device virtio-vga-gl -display gtk,gl=on**: habilita la aceleración 3D y el contexto OpenGL en el dispositivo de visualización. También puedes usar `-display sdl,gl=on`. Necesitas `virglrenderer` y los drivers OpenGL de tu tarjeta.

## Fuentes

[https://wiki.archlinux.org/title/QEMU](https://wiki.archlinux.org/title/QEMU)
[https://wiki.archlinux.org/title/Libvirt](https://wiki.archlinux.org/title/Libvirt)

*Actualizado (2026): saqué `bridge-utils` del bloque de red porque ya no está en los repos oficiales de Arch (el comando `bridge` viene en `iproute2`). Corregí los typos `-aceel kvm` → `-accel kvm` y `id=achi0` → `id=ahci0`. El ISO de blendOS de 2023 es solo un ejemplo: reemplázalo por una imagen actual.*
