---
title: "Cambiar la resolución de Linux en Hyper-V"
date: 2021-05-20T15:59:33-06:00
draft: false
tags: ["linux", "hyper-v", "fedora", "virtualizacion"]
categories: ["guias"]
summary: "Cómo forzar la resolución de una distro Linux dentro de Hyper-V con grubby y el parámetro video=hyperv_fb."
---
Cuando instalas una distro Linux en Hyper-V, la consola se queda en una resolución diminuta y no hay forma de cambiarla desde el menú de la máquina virtual. La salida es pasarle el parámetro de vídeo al kernel.

## Ajustar la resolución

bash
sudo grubby --update-kernel=ALL --args="video=hyperv_fb:1900x1080"


Después reinicia la máquina virtual y listo.

`grubby` viene en Fedora, RHEL y derivados. En Debian o Ubuntu el equivalente es editar `GRUB_CMDLINE_LINUX_DEFAULT` en `/etc/default/grub` y luego correr `sudo update-grub`.

Un detalle: en el apunte original el valor es `1900x1080`, que casi seguro es un typo de `1920x1080`. Usa la resolución real de tu monitor.
