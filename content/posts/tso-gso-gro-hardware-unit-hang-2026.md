---
title: "TSO, GSO, GRO y el 'Detected Hardware Unit Hang' que me tumbó la red"
date: 2026-12-23T21:13:00-06:00
draft: false
tags: ["linux", "redes", "ethtool", "offloads", "proxmox", "homelab"]
categories: ["homelab"]
summary: "Una tarjeta Intel e1000e se colgó, desactivé TSO/GSO/GRO en los cuatro nodos y aprendí qué hace cada offload y cuándo conviene apagarlo."
---

El síntoma: la red de uno de los nodos Proxmox empezó a congelarse por segundos. No eran cables (cero errores en los contadores), no era carga. En el `dmesg` apareció la frase que no quería ver:

```
e1000e ... Detected Hardware Unit Hang
```

Es un problema conocido del driver `e1000e` con ciertas NICs Intel I217/I218/I219: un paquete raro en la cola de transmisión lo deja atorado. La solución recomendada y efectiva es **apagar las descargas de segmentación en la NIC** (`tso off`, `gso off`, `gro off`). Lo apliqué primero en el nodo afectado y luego, por consistencia, en los **cuatro nodos**, con una unidad de systemd para que sobreviva al reinicio:

```ini
# /etc/systemd/system/nic0-offloads.service
[Unit]
Description=Offloads fuera en nic0 (config unificada de la flota)
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/sbin/ethtool -K nic0 tso off gso off gro off sg on
ExecStartPost=/usr/bin/logger -t nic0-offloads "Offloads nic0: TSO/GSO/GRO off, SG on"

[Install]
WantedBy=multi-user.target
```

## Qué hace cada flag

Estas son características que la NIC o el kernel pueden hacer **por software** para mandar menos paquetes por la CPU. Vienen encendidas por default y en un 99% de los casos así deben quedarse.

- **TSO (TCP Segmentation Offload)**: el sistema operativo le pasa a la NIC un bloque grande de datos (hasta 64 KB) y la tarjeta lo parte en los segmentos TCP del tamaño del MSS. Ahorra CPU y syscalls.
- **GSO (Generic Segmentation Offload)**: lo mismo pero hecho en software genérico más tarde, no en la tarjeta. Es la red de seguridad cuando el driver no puede con TSO.
- **GRO (Generic Receive Offload)**: al revés, al recibir junta varios segmentos TCP en un solo buffer grande antes de entregarlos al stack. Ahorra tiempo de CPU.
- **SG (Scatter-Gather)**: la NIC (o el bridge virtual) arma paquetes juntando trozos de memoria dispersa sin copiarlos. Es la base para que TSO/GSO funcionen.
- **LRO**: parecido a GRO pero en hardware; suele preferirse GRO porque LRO puede romper forwarding y capturas.

## Por qué apagarlos a veces

Los offloads son una optimización, y la optimización tiene supuestos. Cuando alguna de estas cosas se rompe, toca desactivarlos:

1. **Bugs del driver.** Es el caso del `e1000e` de arriba: con TSO activo, un descuadre deja la cola colgada y el enlace "se cae" un rato. Con el offload apagado el bug no se dispara.
2. **Captura de tráfico.** Con GRO encendido, `tcpdump` ve paquetes fusionados (ej. 25 KB en uno) que nunca existieron así en el cable. Los timestamps y los tamaños se distorsionan. Para diagnosticar se apaga GRO o se usa `--vlan`… para entonces ya te diste cuenta.
3. **Firewalls/bridges.** Un bridge de Linux o un firewall pueden recibir paquetes que no esperan a esa capa; si ves checksums raros en paquetes que salen por el mismo host, es sospecha.
4. **Virtualización.** Las NIC `virtio` simplifican mucho (y a veces ni ofrecen TSO en el guest); si el guest está detrás de un bridge y ves retransmisiones al enviar desde la VM, prueba apagarlos en el host.

**Cuándo NO apagarlos:** si no hay un síntoma concreto (caídas de enlace, retransmisiones anómalas, capturas corruptas), déjalos encendidos. Apagar TSO/GSO en una NIC a 1 Gbps con virtio no te baja la red (el CPU lo aguanta), pero apagarlos "porque sí" en un servidor con tráfico pesado sí cuesta ciclos.

## La trampa del `sg on`

Aquí hay un detalle que casi me deja los nodos desparejos. En los nodos con Realtek **`r8169`** (la LAN del `delta`), hacer `tso off` hace que el driver **apague también el scatter-gather** como efecto colateral. Si no lo notas, `delta` amanece al otro día con SG apagado y los otros tres con SG encendido. Por eso el servicio lleva `sg on` explícito **al final**: en `e1000e` no hace nada (ya está encendido), pero en `r8169` restaura lo que el driver apagó.

Y una excepción por diseño: la `nic2` de `delta` (la **TP-Link TG-3468** con chip Realtek, la de WAN) **no se toca**. Ahí TSO y GSO van encendidos a propósito: nunca dio problemas y es la interfaz que saca el tráfico a internet.

## Cómo comprobar que quedó

```bash
# antes/después: flags de la interfaz
ethtool -k nic0 | grep -E 'tcp-segmentation|generic-segmentation|generic-receive|scatter-gather'

# errores y colgadas
journalctl -k | grep -i 'hardware unit hang'
ethtool -S nic0 | grep -iE 'err|drop|miss'

# probar la persistencia: ensucia la interfaz y reinicia el servicio
sudo ethtool -K nic0 gro on sg off
sudo systemctl restart nic0-offloads.service
ethtool -k nic0 | grep -E 'gro|scatter-gather'   # deben volver a off/on
```

En mi caso hice justo esa prueba: puse las cuatro NICs a propósito en el estado contrario (GRO encendido, SG apagado) y la unidad las devolvió a la configuración correcta. Eso es lo que pasará en un arranque.

*Actualizado (2026): `nic0-offloads.service` quedó en los cuatro nodos; el `sg on` explícito es por el `r8169` de delta y la `nic2` (TG-3468) se mantiene con TSO/GSO encendidos.*
