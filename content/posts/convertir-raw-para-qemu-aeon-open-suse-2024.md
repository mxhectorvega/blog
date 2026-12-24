---
title: "Convertir .raw para QEMU aeon open suse"
date: 2024-08-19T22:37:59-06:00
draft: true
tags: ["terminal", "virtualizacion"]
categories: ["guias"]
summary: "CONVERTIR .RAW PARA QEMU AEON OPEN SUSE shell xz -d Aeon-Installer.x86_64.raw.xz shell qemu-img convert -f raw…"
---
```shell
xz -d Aeon-Installer.x86_64.raw.xz
```

```shell
qemu-img convert -f raw Aeon-Installer.x86_64.raw -O qcow2 Aeon-Installer.qcow2
```
