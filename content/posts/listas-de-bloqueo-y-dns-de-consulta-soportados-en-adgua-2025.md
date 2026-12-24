---
title: "Listas de bloqueo y DNS recomendados para AdGuard Home"
date: 2025-03-27T10:06:22-06:00
draft: false
tags: ["adguard-home", "dns", "privacidad", "bloqueo"]
categories: ["notas"]
summary: "Las listas de bloqueo y los servidores DNS over HTTPS que uso en AdGuard Home para filtrar publicidad y rastreo en toda la red."
---
## Listas de bloqueo

Para AdGuard Home uso estas dos listas, que se mantienen actualizadas y cubren bastante bien publicidad y rastreo:

- [https://github.com/hagezi/dns-blocklists](https://github.com/hagezi/dns-blocklists)
- [https://github.com/xRuffKez/NRD](https://github.com/xRuffKez/NRD)

## DNS de subida (upstream)

Como resolutores de subida, estos tres servidores por DNS over HTTPS funcionan muy bien:

- [https://dns.google/dns-query](https://dns.google/dns-query)
- [https://dns.cloudflare.com/dns-query](https://dns.cloudflare.com/dns-query)
- [https://dns.quad9.net/dns-query](https://dns.quad9.net/dns-query)

Con esto tienes filtrado en toda la red sin depender de bloqueadores por dispositivo.

## Lo que quedó corriendo en casa (2026)

Con el tiempo esto dejó de ser “una lista bonita” y se volvió la configuración real de la casa. AdGuard Home vive en el CT202 (10.0.0.x), es el único DNS que reparte Kea (junto con el firewall como respaldo filtrado) y hoy tiene cargadas estas listas, con ~600 mil reglas activas:

- AdGuard DNS filter (~192k)
- HaGeZi's Pro (~236k)
- HaGeZi's Encrypted DNS/VPN (~16k)
- Phishing Army (~145k)
- Phishing URL Blocklist (~18k)
- HaGeZi's Badware Hoster (~1k)
- The Big List of Hacked Malware (~13k)
- AdAway Default, deshabilitada

Como respaldo, el Unbound de OPNsense lleva su propio DNSBL con Ag, HaGeZi Pro, DoH/VPN/TOR, Badware Hoster y Phishing Army: 515,392 dominios, actualizados por cron diario. Los upstreams que uso hoy son **DNS over TLS** a `1.1.1.1` y `8.8.8.8` (los DoH de arriba son buena opción si tu resolutor los soporta, pero en el mío quedó DoT).

Dos cosas que aprendí por las malas:

- **El upstream importa poco si el cliente no lo ve.** Lo que de verdad filtra es la cadena: cliente → AdGuard → upstream. Si un dispositivo se salta AdGuard (DNS fijo en el celular, Chrome con DNS seguro), las listas no existen para él. Por eso el DHCP reparte solo AdGuard y el firewall.
- **Probar desde `127.0.0.1` da timeout.** No está roto: el ACL de AdGuard no incluye loopback. La prueba válida se hace desde un cliente de la LAN.

*Actualizado (2026): listas activas y DNSBL verificados en la auditoría de DNS del 6 de diciembre.*
