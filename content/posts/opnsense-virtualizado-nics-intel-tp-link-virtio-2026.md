---
title: "Por qué OPNsense vive en una VM: NICs Intel, TP-Link y virtio"
date: 2026-12-23T21:22:00-06:00
draft: false
tags: ["opnsense", "proxmox", "virtio", "nics", "homelab", "virtualizacion"]
categories: ["homelab"]
summary: "OPNsense pide NICs Intel y las mías son TP-Link baratas con chip Realtek. La salida fue virtualizarlo sobre Proxmox usando virtio."
---

Hay una regla que se repite en el foro de pfSense y de OPNsense: **usa NICs Intel**. `em`, `igb`, `ix` son los drivers que FreeBSD trae bien cuidados y que funcionan sin sobresaltos. Y luego está la realidad de mi cajón: la tarjeta que tengo para la WAN es una **TP-Link TG-3468**, chip Realtek RTL8168/8111, la clásica "barata de las que todo mundo compra". En FreeBSD la maneja `re(4)`/`r8169`, y por experiencia ajena (y por los bugs documentados del driver) no es la tarjeta con la que quieres que tu firewall lleve semanas encendido sin que un enlace se caiga.

Podía comprar una Intel de doble puerto. Pero antes de gastar, había una opción que en mi caso salía gratis: **poner OPNsense a vivir en una máquina virtual sobre Proxmox**.

## Cómo está montado

`delta` (10.0.0.x) es un ProDesk 400 G1. No tiene PCIe para passthrough de tarjetas con comodidad y solo tiene un SSD. Sus NICs físicas:

```
nic0  Intel I217-LM (e1000e)   integrada   -> vmbr0  LAN 10.0.0.x
nic2  TP-Link TG-3468 (r8169)  PCIe        -> vmbr1  WAN ISP (DHCP)
enp4s0 PCIe                    (reserva)   -> vmbr2  WAN2
USB tether (Android)                        -> vmbr3  WAN3
```

Y la VM **100 (OPNsense 26.7.9)** ve cuatro interfaces `virtio`:

```
vtnet0  LAN   10.0.0.x/24        1500  active
vtnet1  WAN   192.168.100.x/24   1500  active
vtnet2  opt1  WAN2               (sin enlace)
vtnet3  opt2  WAN3               (sin enlace)
```

Las IPs de los nodos se fijaron **por MAC** en `/etc/network/interfaces`, no por nombre de interfaz, porque entre arranques el nombre cambia y me despertaría con la LAN del host en el bridge equivocado.

## Lo que ganas y lo que pagas

**Lo que ganas:** OPNsense ya no le habla a los drivers del hardware físico. Ve tarjetas `virtio`, que son parte del hipervisor y están muy bien soportadas. El host, que corre Linux con drivers maduros (e1000e, r8169), es el único que toca el fierro. Y de paso: snapshots, backup de la VM, moverla de nodo si algún día quiero.

**Lo que pagas:** rendimiento en el camino virtual y un salto extra. Los números que medí en septiembre, con iperf3 entre nodos:

```text
veth entre LXC (mismo nodo) .............. 38–41 Gbps
virtio entre VM y host (mismo nodo) ...... 1.7–3.6 Gbps
```

La VM del firewall va **22 veces más lenta** que un contenedor en comunicaciones internas. Suena horrible hasta que miras la otra columna: la WAN es de **350 Mbps simétricos**. El firewall reenvía y el cuello real está tres órdenes de magnitud abajo. Ese "1.7 Gbps" no está limitando nada de lo que sale a internet.

También medí el otro lado con honestidad: cuando OPNsense **origina** tráfico hacia la LAN, se cae a 743–912 Mbps con ~105–152 retransmisiones, mientras todos los demás hosts van a 933 con cero. Investigué si era TSO y lo descarté con un experimento: lo activé en la interfaz y las banderas no cambiaron, porque la NIC virtio de FreeBSD no ofrece esa capacidad. Lo dejé documentado sin resolver, porque el firewall casi nunca origina tráfico: reenvía, y eso está sano.

## Cuándo virtualizar OPNsense y cuándo no

**Tiene sentido:**

- No tienes NICs Intel y sí un servidor Proxmox con CPU decente.
- Tu WAN es de cientos de Mbps, no de 10 Gbps.
- Quieres snapshots, backups y administración remota del firewall (la WebUI de OPNsense va por el tunel, con Access).
- El tráfico pasa por un bridge de Linux que ya tiene drivers estables para el hardware barato.

**No tiene sentido:**

- Tienes NIC Intel y una caja dedicada. Ahí el hardware + FreeBSD es más simple: un solo sistema, un solo punto de fallo.
- Necesitas rendimiento por encima de ~1 Gbps y el firewall es el cuello (para eso: passthrough de PCIe).
- Es un firewall de producción con requisitos de disponibilidad y no hay un nodo de respaldo: `delta` es un solo equipo, un solo SSD, sin redundancia. Si muere ese disco se cae la casa entera. Eso es riesgo real, no teórico.

**El passthrough** (`qm set 100 -hostpci0 0000:XX:00.0`, con la dirección que te dé `lspci -nn`) te da la tarjeta física dentro de la VM: sin virtio, sin driver de host, casi como si fuera una caja. Cuesta: IOMMU activado, un grupo PCIe libre, y la tarjeta deja de existir para Proxmox. Con una sola NIC de LAN no lo haría: me quedaría sin la IP del host. Con Intel en la WAN y otro puerto disponible, lo pensaría.

## El detalle que casi se me pasa

Con `net0..net3` la VM usa `virtio` en las cuatro. En el arranque, el orden de las interfaces importa: si un bridge no está arriba o una NIC cambia de nombre, OPNsense puede reacomodar `vtnet0` y `vtnet1` y quedas con la LAN y la WAN al revés. Por eso las IPs por MAC y los bridges bien fijados no son estética: son la diferencia entre un firewall que arranca solo y uno que hay que ir a arreglar con consola.

*Actualizado (2026): la VM 100 monta OPNsense 26.7.9 con `net0..net3` sobre `vmbr0..vmbr3`; las mediciones de virtio vs veth son de la malla iperf3 de septiembre.*
