---
title: "BBR en el homelab: por qué cambié CUBIC por BBR (y cuándo no sirve)"
date: 2026-12-23T21:55:00-06:00
draft: false
tags: ["redes", "bbr", "tcp", "linux", "sysctl", "homelab", "fq"]
categories: ["homelab"]
summary: "La LAN ya iba a 933 Mbps sin retransmisiones. El cuello estaba en la WAN: por eso todos los nodos corren BBR + fq, y esto es lo que mejora y lo que no."
---

La primera vez que medí la red del homelab con iperf3 me fui con una idea: la LAN estaba perfecta. 17 pares entre nodos cruzando el switch: **931.5 a 934.5 Mbps**, cero retransmisiones, 99.3% del techo teórico (~940 Mbps de un enlace gigabit). No había nada que optimizar ahí: cuando ya estás al 99% del cable, cualquier "truco" de red es decorativo.

El problema estaba en la otra puerta. La **WAN** de Telmex era de 700/342 Mbps asimétricos, con ~15 ms al resolver y algún jitter; y antes, del lado del ISP, con *más* pérdida y latencia. Ahí —en el camino de salida— es donde tiene sentido pelear. Ahí es donde entra **BBR**.

## Qué hacía CUBIC (el default)

Linux trae `cubic` por defecto como control de congestión TCP. CUBIC (y Reno antes) son algoritmos **basados en pérdida**: el emisor incrementa su ventana de congestión hasta que se cae un paquete; cuando hay pérdida, asume que la red está saturada y **reduce la ventana a la mitad**. Esa es toda su señal.

El problema: en un enlace que pierde paquetes por razones que no son congestión — WiFi con interferencia, un salto con buffer chico, una ruta larga, un celular en 4G— CUBIC **castiga igual**. Baja la ventana, entonces la transferencia se sangra, y no vuelve a subir a la misma velocidad si el ping es alto. Es la causa clásica de "tengo 350 Mbps pero un solo flujo me da 40". Además, en enlaces con buffer inflado (bufferbloat), CUBIC llena el buffer y te agrega cientos de milisegundos de latencia antes de notar la pérdida.

## Qué hace BBR

BBR significa **Bottleneck Bandwidth and Round-trip propagation time**. Es de Google (2016) y el kernel lo trae mainline desde la versión 4.9 como `tcp_bbr`. La especificación actual es un Internet-Draft del IETF, `draft-ietf-ccwg-bbr-07` (2 de noviembre de 2026, estado *Experimental*), no un RFC todavía.

La idea es otra: en lugar de esperar a que se caiga un paquete, BBR **estima dos cosas** de la conexión:

- el **ancho de banda del cuello de botella** (*BtlBw*): cuál es la tasa máxima que realmente pasó por el enlace, medida sobre los ACKs;
- el **RTT mínimo** (*RTprop*): cuál es el tiempo de ida y vuelta cuando no hay cola.

Con esas dos estimaciones calcula la ventana adecuada (BtlBw × RTprop) y **marca el ritmo** (*pacing*) de los paquetes para no llenar el buffer. Opera en fases: *Startup* (subir rápido), *Drain* (vaciar la cola que formó), *ProbeBW* (tantear más ancho de banda cada cierto tiempo) y *ProbeRTT* (bajar la ventana un instante para medir el RTT mínimo, una vez cada ~10 segundos).

Resultado práctico: BBR no confunde cualquier pérdida con congestión, **mantiene mejor el caudal en enlaces con pérdida o latencia alta**, y **no llena el buffer**, así que el ping no se dispara mientras descargas. Y si la pérdida supera ciertos umbrales (BBR se defiende viendo cuánto RTT aparece), no satura de más el enlace.

## Lo que puse en la flota

En cada nodo Proxmox y en `omarchy`, un archivo de 62 bytes, modo 644:

```bash
# /etc/sysctl.d/bbr.conf
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
```

Nada más. **`fq`** es el *qdisc* (la cola del kernel) que va de la mano con BBR: BBR calcula el ritmo y `fq` es quien reparte los paquetes en el tiempo, flujo por flujo. Los kernels modernos tienen *pacing* interno en TCP, así que BBR puede funcionar sin `fq`, pero el pareo medido y documentado desde hace años es `fq` — y en una flota conocida, no tiene sentido inventar.

Así se comprueba:

```bash
sysctl -n net.ipv4.tcp_congestion_control        # bbr
sysctl -n net.ipv4.tcp_available_congestion_control  # ... bbr ...
sysctl -n net.core.default_qdisc                 # fq
lsmod | grep tcp_bbr
tc qdisc show dev <iface> | head -1              # qdisc fq ... root
```

## La trampa que sí costó

`net.core.default_qdisc=fq` **no reconfigura las interfaces que ya existen**. Al aplicar en caliente, el host te reporta `default_qdisc: fq` pero la interfaz sigue corriendo `fq_codel`. Hay que forzarlo a mano una vez:

```bash
modprobe tcp_bbr
sysctl --system
tc qdisc replace dev <iface> root fq
```

Un reinicio lo resuelve solo: `default_qdisc` se consulta cuando se crea la interfaz. En la flota quedó verificado tras reiniciar: `bbr` + `fq` + módulo `tcp_bbr` cargado solo, sin nada en `/etc/modules-load.d/`.

## Cuándo mejora de verdad

- **Enlaces con latencia alta o caminos largos** (un VPS lejano, un CDN al otro lado del mundo, un túnel).
- **Enlaces con pérdida que no es congestión**: WiFi movil, un ruteo caprichoso, CGNAT con jitter.
- **Cuando quieres latencia baja mientras hay descarga**: BBR no llena el buffer; CUBIC sí.
- **Como extremo de conexiones**: un servidor con descargas, un NAS expuesto, una estación con `curl` pesado.

## Cuándo NO hace nada (o no es la solución)

- **En la LAN a gigabit**. Si ya vas a 933 Mbps con cero retransmisiones, BBR no te da un solo megabit más: el techo es el cable, no el algoritmo. Las mediciones de la malla (antes y después) dieron idéntico: 934/934.
- **En tráfico que el host solo reenvía.** Esto es importante y me lo tuve que recordar: el control de congestión vive en los **extremos** de la conexión TCP. OPNsense, aunque tenga BBR en la VM (FreeBSD trae sus propias opciones), enrutea paquetes ajenos: no aplica `tcp_congestion_control` a lo que no nace ni muere en él. Si BBR no mueve el WAN en una LAN cliente→internet, el problema no era CUBIC; era MTU/MSS, el enlace, o el proveedor.
- **En DNS** (UDP): en un resolutor como AdGuard/Unbound el beneficio es marginal; se puso por consistencia, no para ganar milisegundos.
- **Como garantía de "justicia"**: BBRv1 tiende a ser más agresivo que CUBIC frente a flujos del otro algoritmo; en una red compartida no es magia. BBRv2/v3 existen en desarrollo, pero en mainline lo que hay es BBRv1 (`tcp_bbr`); no los vendas como disponibles.

## Cómo se aplica y cómo se revierte

```bash
# respaldo antes de tocar (en el nodo)
mkdir -p /root/bbr-rollback-$(date +%Y%m%d)
{ sysctl -n net.ipv4.tcp_congestion_control; sysctl -n net.core.default_qdisc;
  tc qdisc show dev <iface>; } > /root/bbr-rollback-$(date +%Y%m%d)/estado-antes.txt

# instalar el drop-in
scp bbr.conf root@<host>:/etc/sysctl.d/bbr.conf && ssh root@<host> chmod 644 /etc/sysctl.d/bbr.conf
ssh root@<host> 'modprobe tcp_bbr; sysctl --system; tc qdisc replace dev <iface> root fq'

# revertir
rm /etc/sysctl.d/bbr.conf
sysctl -w net.ipv4.tcp_congestion_control=cubic
tc qdisc replace dev <iface> root fq_codel
```

Cambiar la cola raíz de una interfaz viva puede soltar unos paquetes (un parpadeo sub-segundo de DNS si es un resolutor). Programar el cambio o hacerlo tras reinicio evita sustos.

## El resultado, sin inventar

Lo medido y documentado:

```
ANTES/DESPUÉS en la LAN (malla iperf3):  934 Mbps, 0 retransmisiones
config en los 4 nodos + omarchy:        bbr + fq, persistente tras reinicio
```

La LAN no mejoró porque ya estaba en el techo físico. Lo que sí quedó: todas las conexiones que **sí terminan en los nodos** (descargas, actualizaciones, backups, cualquier `curl` en el host) salen de un stack que no confunde pérdida con congestión, y la flota es uniforme. Un homelab no se optimiza adivinando: se mide, se identifica el cuello (que estaba en la WAN), y se aplica el parámetro correcto donde sí aplica.

Eso es BBR. La "B" no es de *bandwidth* solo: es *Bottleneck Bandwidth and Round-trip propagation time*.

## Fuentes

- IETF, **draft-ietf-ccwg-bbr-07**, "BBR Congestion Control", 2 de noviembre de 2026, *Experimental* — `datatracker.ietf.org/doc/html/draft-ietf-ccwg-bbr-07`.
- Linux Kernel Documentation, **IP Sysctl** (`net.ipv4.tcp_congestion_control`, `net.core.default_qdisc`) y **sch_fq** — `kernel.org/doc/html/latest/networking/ip-sysctl.html`.
- Documento interno del homelab: `tcp-bbr-tuning.md` (skill `infrastructure-audit`) y `diagnostico-red.md` (skill `homelab-api-reference`), con la verificación de los cuatro nodos y `omarchy`.
