---
title: "AdGuard Home: cómo dejé el DNS de la casa en un solo lugar"
date: 2026-12-23T21:12:00-06:00
draft: false
tags: ["adguard", "dns", "opnsense", "homelab", "kea", "privacidad"]
categories: ["homelab"]
summary: "Del SERVFAIL de Unbound a un solo resolutor con filtrado para toda la red: AdGuard Home en CT202, Kea, DNSBL y las trampas del camino."
---

Cuando armé el homelab no quería "un DNS" quería **saber qué contesta cada consulta de la casa**. Eso es lo que da AdGuard Home: una interfaz donde ves clientes, consultas bloqueadas y tiempos, y una lista de bloqueo configurable. Lo difícil no fue instalarlo; fue decidir **quién resuelve** y quitar de en medio todo lo que estorbaba.

## El inicio: dos DNS y ninguno bueno

Kea repartía dos servidores: `10.0.0.x` (AdGuard, en el CT202) y `10.0.0.x` (el Unbound de OPNsense). El problema es que **el del firewall devolvía SERVFAIL**. O sea: la mitad de los clientes que caían en el segundo DNS se quedaban sin resolver nada, de forma intermitente. Es el clásico "a unos les funciona y a otros no" que te hace perder una tarde.

En la reconstrucción de noviembre apagué el Unbound de OPNsense y **Kea pasó a repartir solo `10.0.0.x`**. El firewall quedó resolviendo por su `/etc/resolv.conf.local` (OPNsense lo anexa al regenerar resolv.conf) apuntando a 8.8.8.8 y 1.1.1.1, y AdGuard tomó su upstream directo, ya sin pasar por el Unbound de OPNsense.

Trampa que costó tiempo: al apagar Unbound, el `resolv.conf` del firewall quedó **sin nameservers** y cloudflared no arrancaba. La solución no era reencender Unbound: era poner los nameservers en `/etc/resolv.conf.local`, que es el archivo que OPNsense respeta cuando regenera el resto.

## El diseño final: extremo a extremo

El 6 de diciembre hice una auditoría de DNS de extremo a extremo —nodos, CTs, VMs, Docker, el firewall— y quedó así:

```
Clientes de la LAN  ->  10.0.0.x (AdGuard Home)  ->  upstream 1.1.1.1 / 8.8.8.8
                       10.0.0.x  (OPNsense)          respaldo con su propio DNSBL
```

- **AdGuard** es el primario para toda la flota. Kea entrega `10.0.0.x,10.0.0.x` (primario y respaldo).
- **El firewall** ya no es un simple reenvío: tiene **DNSBL propio** (Unbound filtrando con listas, sin depender de AdGuard) y sirve de respaldo **con filtrado**.
- **Docker** usa `10.0.0.x` y `10.0.0.x` en `daemon.json`; los compose que traían `dns:` propio se cambiaron también.
- **Ningún cliente ve `1.1.1.1`**. Solo lo ven AdGuard y el firewall, como upstream.

## El hallazgo que definió todo: no hay recursión posible

Quería que Unbound fuera recursivo (más privacidad, sin tercero de por medio). Lo medí: **TotalPlay bloquea la conversación con los servidores raíz**.

```
198.41.0.4   (root)  -> timeout
199.9.14.201 (root)  -> timeout
192.33.4.12  (root)  -> timeout
Unbound recursivo local  -> SERVFAIL en todo
```

El ISP con CGNAT no deja salir UDP/53 hacia los root servers. Conclusión: en algún punto **tiene que haber un resolutor público**. 1.1.1.1 y 8.8.8.8 sobreviven únicamente como upstream de los dos filtros de la casa. Ningún cliente los usa directamente.

## Qué tiene AdGuard hoy

- **CT202** (dns-stack, 10.0.0.x): AdGuard Home v0.107.79 en el puerto 53 y UI en el 3000. Unbound queda instalado en loopback (`:5335`) pero **fuera de la cadena**, listo para habilitarse si algún día hace falta.
- **Listas activas** (~600 mil reglas): AdGuard DNS filter (~192k), HaGeZi's Pro (~236k), HaGeZi's Encrypted DNS/VPN (~16k), Phishing Army (~145k), Phishing URL Blocklist (~18k), HaGeZi's Badware Hoster (~1k), The Big List of Hacked Malware (~13k). AdAway Default está deshabilitada.
- **DNSBL del firewall**: 515,392 dominios, lista de Ag, HaGeZi Pro, DoH/VPN/TOR, Badware Hoster y Phishing Army; source nets 10.0.0.0/24; cron diario para actualizar.

## Trampas que documenté para no repetir

- **Consulta desde `127.0.0.1` da timeout.** No está roto: la IP de loopback no está en las redes permitidas. Es el ACL haciendo su trabajo. La prueba válida se hace desde 10.0.0.x o desde cualquier cliente de la LAN.
- **El módulo DNSBL no re-bloquea respuestas ya en caché.** Después de activarlo hay que limpiar la caché o esperar el TTL, o ves "bloqueado en el matcher pero el tráfico sigue saliendo". Se limpia con `unbound-control -c /var/unbound/unbound.conf flush_zone .`.
- **`configctl unbound restart`** es lo que carga el módulo `python-dnsbl`; el endpoint `service/dnsbl` solo dispara la descarga.
- **El shell de OPNsense es csh**: `2>&1`, `$(...)` y variables fallan. Todo script va por `ssh root@10.0.0.x "sh -s" < script`.
- **CT202 y el firewall usan upstreams públicos a propósito**: son los resolutores; apuntarlos a sí mismos los deja sin resolver al arrancar.

## Cuándo usar AdGuard Home y cuándo no

**Sí:**

- Quieres un solo punto para bloquear publicidad/rastreo en todos los dispositivos sin instalar bloqueadores por aparato.
- Quieres visibilidad: qué consulta cada cliente, cuántas se bloquean, qué dominios se repiten.
- Tienes una red plana con un firewall que puede entregar un DNS fijo por DHCP.

**No:**

- Solo tienes un servidor y no quieres un punto de fallo extra. Aquí por eso el firewall lleva DNSBL propio como respaldo.
- Necesitas recursión pura sin terceros: con TotalPlay no se puede (los root no responden); tendrías que cambiar de ISP o usar un resolutor público.
- Tienes VLANs y cientos de clientes: la gestión de ACL y listas se vuelve otro proyecto en sí.

*Actualizado (2026): configuración vigente tras la auditoría de DNS del 6 de diciembre; Kea reparte 10.0.0.x,10.0.0.x y el Unbound de OPNsense quedó encendido solo como DNSBL de respaldo.*
