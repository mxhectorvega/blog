---
title: "Reciclar un ONT de Totalplay como AP: el WiFi sí puentea"
date: 2026-12-23T21:15:00-06:00
draft: false
tags: ["wifi", "ont", "totalplay", "redes", "opnsense", "homelab"]
categories: ["homelab"]
summary: "Intenté convertir un HG8145X6-10 de repuesto en punto de acceso bajo OPNsense. De paso aprendí que su WiFi sí puentea a la LAN (con cable), y que su IPv6 vuelve solo."
---

Tenía un ONT **Totalplay HG8145X6-10** de repuesto, sin fibra, juntando polvo. La idea: convertirlo en **punto de acceso WiFi** de la casa, colgado de la red de OPNsense, para no comprar otro AP. El reto es que estos equipos odian que los administres: el firmware del carrier bloquea root/SSH, el panel tiene partes muertas y el CLI es un wrapper duro.

## Lo que no funcionó (y por qué)

- **Escribir la config por CLI**: el `shell` solo deja usar `curl`, `exit` y `getcustominfo.sh`. `curl -T` exfiltra archivos legibles; `curl -o` solo crea archivos nuevos. El `hw_ctree.xml` es root 600 y no se puede sobrescribir.
- **TR-069 / ACS propio**: apunté el equipo a un ACS mío por el panel. Pero el cliente CWMP necesita una **WAN de servicio** para amarrarse (`ServiceNum: 0`, "Inform test failed"). Sin canal, el ACS no recibe nada.
- **Darle WAN por Ethernet**: marqué LAN4 como puerto L3 ("HG port"), creé una WAN enrutada, y nada: las dos WAN reportaban `Disconnected` con 0 paquetes. El panel rechaza máscara /32 porque su LAN es /24.
- **Firmware modificado**: el Secure Boot está activo (`check security config` lo confirma), así que un firmware sin firma no entra. OpenWrt además queda descartado: el SoC HiSilicon SD5116 no tiene soporte en el kernel upstream.

## El hallazgo: el WiFi ya puentea a la LAN

Contra lo que decían intentos anteriores ("el WiFi no puentea sin su DHCP/NAT"), lo medí con un dongle USB asociado a su SSID:

```
dhcp_server_identifier = 10.0.0.x      <- el Kea de la casa
routers ............... = 10.0.0.x      <- gateway OPNsense
domain_name_servers ... = 10.0.0.x     <- DNS AdGuard
dhcp_lease_time ....... = 4000
```

O sea: su WiFi **entrega IP del DHCP de la casa**; su propio DHCP está apagado y es un puente limpio a la LAN. Lo que hacía falta era darle salida por cable a esa parte del equipo. Y ahí estaba la parte no obvia: **hay que marcar LAN4 como L3 ("HG port") y conectar un cable extra de LAN4 al switch**. Con el cable de LAN3 (uplink del cableado) no basta: al quitarlo por completo, los clientes WiFi quedaban asociados pero sin navegar, y se restauraban al reconectar. Los dos cables son necesarios.

## El IPv6 pirata

Tras una re-provisión del carrier, el equipo volvió a anunciarse como **router IPv6** en la LAN (`fe80::1 ... router 00:00:5E:00:53:01`). Se apagó en `LAN -> DHCPv6 Server` quitando **las dos** casillas:

- `Enable Route Advertisement`
- `Enable DHCPv6 Server`

Verificado en el aire, no solo en el panel: captura en su WiFi, forzando un Router Solicitation (`nmcli down/up`), y **cero Router Advertisements** de vuelta. Ojo: el RA **se reactiva solo tras cada re-provisión** del carrier; hay que re-verificar después de cada reset.

## Claves de operación del CLI

- **`reboot` no existe** (`ERROR::Command is not existed`). El reinicio es **`reset`** (`USAGE: reset -- reset board`). Hay que verificar la caída real (~30-40 s).
- **`save data`** (responde `success!`) persiste la config en flash. Sin eso, reinicias y vuelves a lo de antes.
- El panel y el telnet limitan sesiones concurrentes: cada script que abre sesión tumba la más vieja. Libera la sesión colgada antes de entrar.
- Nunca muevas la IP de LAN de un equipo cuyo lado WAN está cerrado: panel y CLI se alcanzan solo por la LAN.

## Estado final

```
Rol ................. AP WiFi de la casa (bajo OPNsense, sin NAT propio)
IP de gestión ....... 10.0.0.x (LAN)
WiFi ................ puentea a la LAN; IP del Kea de la casa
DHCP propio ......... APAGADO
IPv6 (RA/DHCPv6) .... APAGADOS (verificado en el aire)
Puerto LAN4 ......... marcado como L3 "HG port" + cable al switch
Config .............. persistida con `save data`
SSID ................ el carrier los revirtió a Totalplay-XXXX / -5G
root/SSH ............ bloqueado por firmware (pendiente: USB/UART)
```

## Cuándo te sirve y cuándo no

**Te sirve** si tienes un CPE de repuesto con WiFi que puedas dejar como AP tonto: un router/firewall propio (en mi caso OPNsense) ya hace DHCP y routing, y solo necesitas un puente inalámbrico. La trampa es el IPv6 y los cables extra, no la config WiFi.

**No te sirve** si esperas administrar el equipo (root, OpenWrt, firmware alterno): el Secure Boot del firmware del carrier lo impide por software, y el control total queda en un adaptador USB-TTL a los pads UART, o en un firmware más viejo pero firmado por el carrier.

*Actualizado (2026): bitácora de la sesión del 16 de noviembre; la prueba del puerto LAN4 y del IPv6 en el aire se hizo en producción.*
