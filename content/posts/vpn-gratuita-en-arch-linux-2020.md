---
title: "VPN gratuita en Arch Linux"
date: 2020-10-04T23:09:09-06:00
draft: true
tags: ["arch", "debian", "redes", "homelab"]
categories: ["guias"]
summary: "VPN GRATUITA EN ARCHLINUX Descargar WireGuard sudo pacman -S wireguard-tools openresolv Descargar el .conf del país…"
---
Descargar WireGuard

```
sudo pacman -S wireguard-tools openresolv
```

Descargar el .conf del país favorito desde la web de servidores gratuitos WireGuard resolviendo el código captcha:

```
https://akunssh.net/wireguard-vpn-server/
https://sshocean.com/wireguard
```

Copiar el archivo .conf al directorio WireGuard: 

```
sudo cp nombre_del_archivo.conf /etc/wireguard/wg0.conf
```

Iniciar VPN:

```
wg-quick up wg0
```

Detener VPN

```
wg-quick down wg0
```

**Nota**:
En otras distribuciones GNU Linux esta dispobible uncamente cambia el metodo de instalacion por apt, emerge, yum, ect etc.
