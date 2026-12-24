---
title: "Instalar facil kernel xanmod en Fedora Linux"
date: 2023-09-16T14:07:10-06:00
draft: true
tags: ["fedora"]
categories: ["guias"]
summary: "INSTALAR FACIL KERNEL XANMOD EN FEDORA LINUX Habilitar el repositorio de terceros: sudo dnf copr enable…"
---
Habilitar** el repositorio de terceros:

```
sudo dnf copr enable rmnscnce/kernel-xanmod
```

Instalar el kernel (no ocupa pre instalar paquetes):

```
sudo dnf in kernel-xanmod-edge
```

**Fuente:** [copr.fedorainfracloud.org/coprs/rmnscnce/kernel-xanmod](copr.fedorainfracloud.org/coprs/rmnscnce/kernel-xanmod)

![Instalar facil kernel xanmod en Fedora Linux](/images/telegram/photo_227@16-09-2023_14-07-10.jpg)
