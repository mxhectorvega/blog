---
title: "Solucionar problemas de red no activa"
date: 2020-10-05T00:04:29-06:00
draft: true
tags: ["arch", "redes"]
categories: ["guias"]
summary: "SOLUCIONAR PROBLEMAS DE RED NO ACTIVA Revisar estado de conexiones: sudo systemctl status systemd-networkd.service…"
---
Revisar estado de conexiones:

```
sudo systemctl status systemd-networkd.service

sudo systemctl status systemd-resolved.service
```

En caso de que no este activo ejecutar lo siguiente:

```
sudo systemctl enable --now  systemd-networkd.service

sudo systemctl enable --now systemd-resolved.service
```

Si desea una IP estatica, debe crear un archivo:

```
sudo nano /etc/systemd/network/static.network
```

Conteniendo...

```
[Match]
Name=en*

[Network]
Address=192.168.1.x/24
Gateway=192.168.1.x
DHCP=yes
DNS=192.168.1.x
```
