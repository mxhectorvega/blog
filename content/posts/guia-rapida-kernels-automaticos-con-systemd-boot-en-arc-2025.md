---
title: "Guía rápida: kernels automáticos con systemd-boot en Arch Linux"
date: 2025-12-20T15:16:11-06:00
draft: true
tags: ["arch", "terminal"]
categories: ["guias"]
summary: "Guía rápida: kernels automáticos con systemd-boot en Arch Linux Instala: shell sudo pacman -S systemd-ukify…"
---
**Instala:**

```shell
sudo pacman -S systemd-ukify mkinitcpio-systemd-tool
```

**Paquetes utilizados en esta operacion:**
- systemd-boot: gestor de arranque
- kernel-install: entradas BLS
- mkinitcpio: initramfs
- mkinitcpio-systemd-tool: integra mkinitcpio
- systemd-ukify: opcional

**Configura /etc/kernel/cmdline colocando la el PARTUUID de tu partición root (ejemplo):**

```shell
root=PARTUUID=555a475a-2483-4c2b-a614-7bc9d7ef2540 rw rootfstype=ext4 noatime mitigations=off
```

**Entradas:**
Cada kernel genera .conf en /boot/loader/entries/

**Comandos:**

```shell
sudo kernel-install all
bootctl list
uname -r
cat /proc/cmdline
```

**Conclusión:**
Actualizaciones generan entradas automáticas en systemd-boot, cmdline asegura uniformidad y bootctl/uname validan rápido.

![Guía rápida: kernels automáticos con systemd-boot en Arch Linux](/images/telegram/photo_264@20-12-2025_15-16-11.jpg)
