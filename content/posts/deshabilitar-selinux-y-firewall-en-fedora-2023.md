---
title: "Deshabilitar selinux y firewall en Fedora"
date: 2023-09-16T14:29:08-06:00
draft: true
tags: ["fedora"]
categories: ["guias"]
summary: "DESHABILITAR SELINUX Y FIREWALL EN FEDORA Deshabilitar firewall: sudo systemctl disable firewalld Deshabilitar…"
---
Deshabilitar firewall:

```
sudo systemctl disable firewalld
```

Deshabilitar SELinux:

```
sudo nano /etc/selinux/config
```

Cambiar *enable* por *disabled*:

```
SELINUX=disabled
```

**NOTA:** solo es para fines específicos testing.

![Deshabilitar selinux y firewall en Fedora](/images/telegram/photo_228@16-09-2023_14-29-08.jpg)
