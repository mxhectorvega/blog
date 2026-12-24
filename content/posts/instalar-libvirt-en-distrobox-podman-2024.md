---
title: "Instalar LIBVIRT en distrobox (podman)"
date: 2024-08-19T22:35:09-06:00
draft: true
tags: ["terminal", "virtualizacion", "redes"]
categories: ["guias"]
summary: "INSTALAR LIBVIRT EN DISTROBOX (PODMAN) Instalar todo lo necesario: shell distrobox create --pull --root --init…"
---
Instalar todo lo necesario:

```shell
distrobox create --pull --root --init --unshare-all --image registry.opensuse.org/opensuse/distrobox:latest --name libvirtd --additional-flags "-p 2222:22" --init-hooks "zypper in -y --no-recommends openssh-server patterns-server-kvm_server patterns-server-kvm_tools qemu-arm qemu-ppc qemu-s390x qemu-extra qemu-linux-user qemu-hw-display-virtio-gpu-pci qemu-hw-display-virtio-gpu && systemctl enable sshd.service && systemctl enable virtqemud.socket virtnetworkd.socket virtstoraged.socket virtnodedevd.socket && usermod -aG libvirt $USER"
```

Crear lanzador de applicacion virt-manager:

```shell
distrobox-enter --root libvirtd -- distrobox-export --app virt-manager
```

Eliminar contenedor:

```shell
sudo podman rm -f libvirtd
```

Fuente: [distrobox.it/posts/run_libvirt_in_distrobox](distrobox.it/posts/run_libvirt_in_distrobox)
