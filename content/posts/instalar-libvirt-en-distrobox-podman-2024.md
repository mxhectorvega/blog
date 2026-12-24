---
title: "Instalar libvirt en un contenedor distrobox con Podman"
date: 2024-08-19T22:35:09-06:00
draft: false
tags: ["distrobox", "podman", "libvirt", "virt-manager", "virtualización"]
categories: ["guias"]
summary: "Cómo levantar libvirt y virt-manager dentro de un contenedor distrobox sobre openSUSE, exportar la app al escritorio y borrar el contenedor cuando ya no lo necesites."
---
## Crear el contenedor con todo lo necesario

```bash
distrobox create --pull --root --init --unshare-all --image registry.opensuse.org/opensuse/distrobox:latest --name libvirtd --additional-flags "-p 2222:22" --init-hooks "zypper in -y --no-recommends openssh-server patterns-server-kvm_server patterns-server-kvm_tools qemu-arm qemu-ppc qemu-s390x qemu-extra qemu-linux-user qemu-hw-display-virtio-gpu-pci qemu-hw-display-virtio-gpu && systemctl enable sshd.service && systemctl enable virtqemud.socket virtnetworkd.socket virtstoraged.socket virtnodedevd.socket && usermod -aG libvirt $USER"
```

## Crear el lanzador de la aplicación virt-manager

```bash
distrobox-enter --root libvirtd -- distrobox-export --app virt-manager
```

## Eliminar el contenedor

```bash
sudo podman rm -f libvirtd
```

Fuente: [distrobox.it/posts/run_libvirt_in_distrobox](distrobox.it/posts/run_libvirt_in_distrobox)
