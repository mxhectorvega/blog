---
title: "Solucionar la red que no está activa con systemd-networkd"
date: 2020-10-05T00:04:29-06:00
draft: false
tags: ["linux", "arch", "redes", "systemd", "guia"]
categories: ["guias"]
summary: "Revisar, habilitar y dejar IP fija en systemd-networkd y systemd-resolved cuando la conexión no levanta."
---
## Revisa el estado de los servicios

Cuando me quedo sin red en una máquina con systemd-networkd, lo primero que hago es ver si los servicios están vivos:

```bash
sudo systemctl status systemd-networkd.service
sudo systemctl status systemd-resolved.service
```

## Actívalos si están apagados

Si aparecen como `inactive` o `disabled`, se levantan y quedan habilitados para el próximo arranque:

```bash
sudo systemctl enable --now systemd-networkd.service
sudo systemctl enable --now systemd-resolved.service
```

Un detalle que me costó un rato: `systemd-resolved` necesita que `/etc/resolv.conf` apunte a su stub (`/run/systemd/resolve/stub-resolv.conf`). Si el DNS sigue sin responder, revisa ese enlace antes de seguir peleando.

## IP fija con un archivo .network

Para dejar una dirección estática, crea el archivo de configuración:

```bash
sudo nano /etc/systemd/network/static.network
```

Con algo así dentro:

```ini
[Match]
Name=en*

[Network]
Address=192.168.1.x/24
Gateway=192.168.1.x
DNS=192.168.1.x
```

Ojo con un detalle del ejemplo original: traía también `DHCP=yes`. Si quieres IP fija de verdad, quítalo o ponlo en `no`; si lo dejas, el equipo puede pedir dirección por DHCP y pelearse con la estática.

Después recarga el servicio:

```bash
sudo systemctl restart systemd-networkd.service
```
