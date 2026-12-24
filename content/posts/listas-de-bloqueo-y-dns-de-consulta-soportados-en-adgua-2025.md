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
