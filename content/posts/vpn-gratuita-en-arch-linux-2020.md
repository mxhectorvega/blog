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

## Lo que haría hoy (2026)

No volvería a usar servidores gratuitos de WireGuard de esos sitios. Un `wg0.conf` bajado de un foro es confiar tu tráfico a un desconocido (y muchas veces esos servidores desaparecen a la semana). Peor aún: descargar el `.conf` de una web con captcha es el tipo de paso donde uno termina pegando su IP y su llave en cualquier lugar.

Lo que sí uso en el homelab es **Tailscale** como acceso de entrada a la LAN, con OPNsense como *subnet router* anunciando `10.0.0.0/24` (ruta ya aprobada). Así entro a las IPs normales de la casa desde fuera **sin abrir un puerto**. Un par de cosas que aprendí:

- El cliente de Linux necesita `--accept-routes` o no te instala la ruta a la LAN aunque la vea anunciada.
- No hay exit node: el Tailscale solo sirve para entrar a la LAN, no para salir a internet por casa.
- La VPN “completa” sigue pospuesta hasta tener hardware más potente: el análisis de costo y flujo ya está, no hace falta rehacerlo.

**Cuándo sí usar un túnel libre tipo WireGuard:** para ocultar tu IP o probar una red. **Cuándo no:** para conectarte a tu propio servidor; para eso, Tailscale o WireGuard en tu propio nodo, no en el de un tercero.

*Actualizado (2026): nota con la postura actual (Tailscale + subnet router); el WireGuard gratuito ya no es mi método.*
