---
title: "Kernels automáticos con systemd-boot en Arch Linux"
date: 2025-12-20T15:16:11-06:00
draft: false
tags: ["arch linux", "systemd-boot", "kernel", "mkinitcpio"]
categories: ["guias"]
summary: "Configuración rápida para que systemd-boot genere entradas de arranque automáticas con kernel-install, mkinitcpio y una cmdline uniforme."
---
## Paquetes
```bash
sudo pacman -S systemd-ukify mkinitcpio-systemd-tool
```

En esta operación se usan:
- `systemd-boot` como gestor de arranque.
- `kernel-install` para las entradas BLS.
- `mkinitcpio` para el initramfs.
- `mkinitcpio-systemd-tool` para integrar mkinitcpio.
- `systemd-ukify` como opcional.

## Configurar la línea de comandos
Edita `/etc/kernel/cmdline` y coloca el PARTUUID de tu partición root. Ejemplo:

```bash
root=PARTUUID=555a475a-2483-4c2b-a614-7bc9d7ef2540 rw rootfstype=ext4 noatime mitigations=off
```

## Entradas y validación
Cada kernel genera un `.conf` en `/boot/loader/entries/`.

```bash
sudo kernel-install all
bootctl list
uname -r
cat /proc/cmdline
```

## Conclusión
Las actualizaciones generan entradas automáticas en systemd-boot; la cmdline mantiene uniformidad y `bootctl`/`uname` permiten validar rápido.

*Nota: revisa que `mkinitcpio-systemd-tool` esté disponible en los repos oficiales o en AUR, y que el comando `kernel-install` de tu versión acepte la sintaxis usada.*

![Kernels automáticos con systemd-boot en Arch Linux](/images/telegram/photo_264@20-12-2025_15-16-11.jpg)
