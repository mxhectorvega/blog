---
title: "Instalar el kernel Xanmod en Fedora desde un COPR"
date: 2023-09-16T14:07:10-06:00
draft: false
tags: ["fedora", "kernel", "xanmod"]
categories: ["guias"]
summary: "Habilitar el COPR de Xanmod en Fedora e instalar kernel-xanmod-edge sin paquetes previos."
---
## Habilitar el repositorio

Xanmod es un kernel con parches orientados al rendimiento. En Fedora se instala desde un COPR de terceros:

```bash
sudo dnf copr enable rmnscnce/kernel-xanmod
```

## Instalar el kernel

```bash
sudo dnf in kernel-xanmod-edge
```

No hace falta instalar paquetes previos: el propio paquete se encarga de lo necesario.

**Fuente:** [copr.fedorainfracloud.org/coprs/rmnscnce/kernel-xanmod](copr.fedorainfracloud.org/coprs/rmnscnce/kernel-xanmod)

![Instalar el kernel Xanmod en Fedora desde un COPR](/images/telegram/photo_227@16-09-2023_14-07-10.jpg)
