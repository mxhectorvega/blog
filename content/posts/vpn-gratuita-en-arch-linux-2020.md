---
title: "VPN gratuita con WireGuard en Arch Linux"
date: 2020-10-04T23:09:09-06:00
draft: false
tags: ["linux", "arch", "wireguard", "vpn"]
categories: ["guias"]
summary: "Instalación y uso de WireGuard en Arch Linux con un archivo .conf de servidores gratuitos."
---
## WireGuard en Arch Linux

### 1. Instalar WireGuard

```bash
sudo pacman -S wireguard-tools openresolv
```

### 2. Descargar el .conf

Descarga el archivo `.conf` del país que prefieras desde algún servicio de servidores WireGuard gratuitos, resolviendo el captcha:

```
https://akunssh.net/wireguard-vpn-server/
https://sshocean.com/wireguard
```

### 3. Copiar el .conf al directorio de WireGuard

```bash
sudo cp nombre_del_archivo.conf /etc/wireguard/wg0.conf
```

### 4. Iniciar la VPN

```bash
wg-quick up wg0
```

### 5. Detener la VPN

```bash
wg-quick down wg0
```

**Nota:** en otras distribuciones GNU/Linux también está disponible; solo cambia el método de instalación (apt, emerge, yum, etc.).
