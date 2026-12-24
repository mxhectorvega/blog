---
title: "Instalar QEMU y virt-manager en Aeon (openSUSE)"
date: 2024-08-20T00:47:27-06:00
draft: false
tags: ["qemu", "virt-manager", "aeon", "opensuse", "kvm"]
categories: ["guias"]
summary: "Instala el stack de virtualización KVM con QEMU y virt-manager en Aeon usando transactional-update."
---
## Instalar los patrones de KVM

Aeon es una distro inmutable, así que los paquetes no se instalan con `zypper` directo: hay que usar `transactional-update`. Los patrones `kvm_server` y `kvm_tools` traen QEMU, libvirt y virt-manager:

```bash
sudo transactional-update pkg install -t pattern kvm_server kvm_tools
```

## Reiniciar para entrar a la nueva snapshot

Los cambios quedan aplicados en una snapshot nueva, así que hay que reiniciar para usarlos:

```bash
sudo transactional-update reboot
```

Después del reinicio ya deberías tener `virt-manager` disponible en el menú.
