---
title: "MSS clamping en OPNsense: cuando la red navegaba a medias"
date: 2026-12-23T21:20:00-06:00
draft: false
tags: ["opnsense", "redes", "mtu", "mss", "homelab", "firewall"]
categories: ["homelab"]
summary: "El homelab se quedó sin WAN y al reconectarlo las páginas cargaban a medias. El problema no era el ISP ni DNS: era el MSS."
---

A mediados de octubre el homelab se quedó **sin salida a internet**. Telmex falló la instalación en la casa nueva, OPNsense se quedó sin WAN (la sesión PPPoE no levantaba) y todo lo que dependía de internet —cloudflared, Tailscale, AdGuard— se arrastró con eso. La LAN nunca se cayó: sin WAN, la red local y los servicios que no salen a internet siguen vivos.

La reconstrucción vino hasta el 13 de noviembre. Y ahí apareció un problema que no se va con reiniciar nada: **las páginas cargaban a medias, TLS se colgaba a los pocos segundos y las sesiones SSH se pegaban**. El diagnóstico rápido era sospechar del ISP. El diagnóstico correcto era el tamaño de los paquetes.

## Qué cambié primero

Saqué el PPPoE. La WAN pasó a **DHCP**: un cable con internet y listo, sin configurar nada en el módem. Eso es lo cómodo, pero también es lo que cambió el escenario: la interfaz ya no era PPPoE (MTU 1492), sino una Ethernet normal que además pasa por el NAT del módem del ISP (doble NAT). En el camino, algunos caminos hacia afuera siguen anunciando un MTU grande aunque en algún salto exista un encuadre más chico.

El síntoma clásico de un **MTU black hole**: la conexión TCP se establece porque el handshake (SYN/SYN-ACK) es chiquito, pero en cuanto empiezan a viajar segmentos llenos de datos, el paquete se descarta en silencio en algún salto. El cliente sigue creyendo que caben y reintenta; el servidor espera. Se ve como "carga a medias", como TLS que se queda colgado, como SSH que se pega tras el login.

## El arreglo: MSS clamping

En OPNsense activé **MSS clamping en las tres WAN** (`wan`, `opt1`, `opt2`), con un valor de **1400**. Ese fue el cambio que arregló todo.

La idea: TCP negocia el **MSS** (*Maximum Segment Size*) en los paquetes SYN. Si el firewall reescribe ese campo a la baja, ambos extremos desde el principio aceptan segmentos que caben en el camino. No hay que descubrir nada en vivo ni depender de que a alguien se le ocurra mandar un ICMP Fragmentation Needed que quizá nunca regresa.

```text
MSS configurado en OPNsense .......... 1400
Lo que se ve en pf .................... max-mss 1360
```

¿Por qué 1360 si puse 1400? Porque en pf el `max-mss` es el **tamaño del payload TCP**: a los 1400 le resta los 40 bytes de cabecera IP + TCP. O sea: el MTU efectivo queda en 1400, segmento de datos 1360. Ojo con esa resta: si copias el número de otro lado sin entenderlo, quedas con 40 bytes de menos (inofensivo) o con segmentos que no caben (no tan inofensivo).

Así se comprueba que quedó aplicado:

```bash
# desde OPNsense
pfctl -sr | grep max-mss

# en una captura, mirar el MSS que ofrecen los SYN
tcpdump -ni vtnet1 'tcp[tcpflags] & tcp-syn != 0' -c 5
```

## Por qué 1400 y no 1492 ni 1500

Porque no hace falta ser exacto, hace falta **dejar margen**. El número tiene que ser lo bastante chico para pasar por cualquier encapsulado o enlace del camino (PPPoE se queda en 1492; túneles y VPNs dejan menos; un CGNAT en medio a veces estropea ICMP). 1400 es un valor conservador y probado: baja 3% el tamaño útil de cada segmento y no se nota en throughput, pero elimina los black holes.

**Cuándo sí aplica:**

- WAN con PPPoE (MTU 1492 en vez de 1500).
- Doble NAT / CGNAT donde el ICMP de "fragment needed" no llega o se filtra.
- Túneles (WireGuard, IPsec, Tailscale) o cualquier encapsulado.
- Cuando el síntoma es exactamente "conexiones chicas sí, transferencias grandes no".

**Cuándo no aplica:**

- Una Ethernet limpia extremo a extremo, 1500, sin túneles: ahí el clamping sobra.
- Si **no** hay pérdida de paquetes; si hay pérdida aleatoria, es otra cosa.
- Para arreglar velocidad: el MSS no "acelera" la red, solo evita paquetes que se tumban. Si el problema es caudal, el MSS no es la respuesta.

## ¿Y QoS?

Para que quede claro, porque es común mezclarlo: **QoS consta de colas y priorización, no de MTU**. Un esquema QoS (ALTQ/limiter en pf) decide a qué tráfico se le da prioridad o se le limita el ancho de banda cuando hay congestión. En una línea de 350 Mbps simétrica con LAN gigabit y sin saturación, no hay cola que gestionar: QoS no habría arreglado ni un solo TLS colgado. Lo que hacía falta era que los segmentos **cupieran**.

Lo dejé así: tres WAN con MSS clamping 1400 y `Default Gateway Switching` activado (aunque solo haya un uplink vivo a la vez). Con eso las páginas dejaron de cargar a medias y las sesiones dejaron de pegarse.

## Lo que me quedó de lección

- Antes de echarle la culpa al ISP, revisa **MTU y MSS**: un handshake ok con transferences que se cuelgan es la firma más clara de un black hole.
- "Carga a medias" no es un diagnóstico. Es un síntoma. El diagnóstico se hace mirando paquetes, no adivinando.
- Un valor conservador y fijo (1400) le gana a intentar ser exacto.

*Actualizado (2026): este post sale de la reconstrucción de la WAN del 13 de noviembre, cuando la red pasó de PPPoE a DHCP, se fijaron las IPs por MAC en `delta` y se activó MSS clamping en `wan`, `opt1` y `opt2`.*
