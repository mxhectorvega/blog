---
title: "Del portátil viejo a ZFS en el host: por qué dejé TrueNAS y cómo llegué a Proxmox"
date: 2026-12-25T00:45:00-06:00
draft: false
tags: ["proxmox", "truenas", "zfs", "homelab", "almacenamiento", "historia"]
categories: ["homelab"]
summary: "No salté de TrueNAS a Proxmox: pasé por TrueNAS virtualizado dentro de Proxmox. Estas son las tres etapas, el cambio de discos que forzó la decisión y por qué ZFS quedó directo en el host."
---

Esta no es una comparación de software. Es una historia de capas: qué puse encima de qué, en qué orden, y en qué momento el orden dejó de tener sentido. Casi todos los que arman un homelab pasan por el mismo camino, y casi todos empiezan con lo que tenían a mano: yo empecé con **portátiles viejos**.

## Etapa 0: los portátiles usados como servidores

Antes de que esto fuera un "homelab", era una repisa con laptops que ya no usaba. Por ahí pasaron Arch Linux, Fedora Server, Alpine y Debian:

```text
Arch           control total, y me enseno a mantener un sistema
Fedora Server  paquetes al dia, SELinux de fabrica
Alpine         la sorpresa: cabe en cualquier cosa
Debian         el que se quedo callado y no me fallo
```

¿Por qué portátiles? Porque el presupuesto y el espacio mandan. Y funcionan: para DNS, archivos o un servicio chico, un portátil viejo con Linux sobra. El problema no es la idea, es el **techo**: disco chico, RAM escasa, una batería muriendo, y una sola máquina que cuando se apaga se lleva todo. Cada una me enseño una parte del oficio —virtualización, particiones, montajes, servicios— antes de que tuviera un solo servidor de verdad.

## Etapa 1: TrueNAS, almacenamiento en serio

El salto fue por **almacenamiento**. Cuando lo que quieres guardar deja de ser un par de carpetas, aparece ZFS y aparece TrueNAS: snapshots, integridad, replicación, una interfaz para administrar discos sin ser experto. Y como primer NAS completo, cumple: te obliga a entender pools, vdevs y datasets.

El problema es el otro lado: TrueNAS es una **appliance**. Si quieres además máquinas virtuales y contenedores con la libertad de un host, ahí no están. Y yo quería las dos cosas.

## Etapa 2: TrueNAS virtualizado dentro de Proxmox

La solución que se ve obvia: poner Proxmox como host y correr **TrueNAS como máquina virtual**, pasándole los discos. Así tenía el NAS con su interfaz y un host de virtualización debajo, en la misma caja.

Funcionó. Durante un rato. Hasta que le hice la cuenta:

- **La RAM es el recurso que no perdona.** Un NAS con ZFS quiere memoria para su caché (el *ARC*), y una VM necesita su propio sistema encima. Cuando tienes poca RAM, virtualizar el almacenamiento significa prestarle a la capa de arriba la memoria que la capa de abajo necesita. Y no crece: el kit era un equipo de escritorio, no un servidor con ranuras libres.
- **Un solo host.** La razón de aislar el almacenamiento en su propia VM es poder moverlo, reiniciarlo o duplicarlo. Con **una sola máquina**, esa ventaja se vuelve overhead: una capa más que administrar, actualizar y cuidar, sin ningún beneficio que cobrar.
- **Los discos no mejoraban con el intermediario.** El disco es el disco: pasarlo por una VM es sumar puntas donde se puede perder el rendimiento.

Sé que el detalle de las fechas se me va: fue en **2025, entre septiembre y noviembre**, cuando cambié el almacenamiento de discos de **2.5" a discos 3.5" HDD**. Ese cambio de discos fue el que forzó el rearmado y, con él, la decisión.

## Etapa 3: ZFS directo en el host, y TrueNAS fuera

La decisión fue quitar la capa de en medio: **Proxmox con ZFS en el host**. Los discos los ve el host, no un invitado. Lo que se ganó:

```text
RAM       al ARC, no a la RAM de una VM que hace de NAS
capas     una menos que administrar, respaldar y actualizar
discos    acceso directo: sin virtualizar el almacenamiento
consola   el mismo lugar para pools, VMs y contenedores
```

Y algo que en aquel momento no importaba pero ahora sí: el almacenamiento del host puede servir a **varios** consumidores —archivos, medios, respaldos— desde el mismo pool, sin que uno tenga que pasar por el otro.

## Lo que se verifica hoy (que la decisión sigue en pie)

Un par de años de uso después, no me arrepiento. El estado actual, sin decorar:

```text
hosts         4 nodos Proxmox, SIN cluster (cada uno hace lo suyo)
almacenamiento pools ZFS en el host (uno por nodo, segun discos)
contenedores  LXC para servicios, VMs para los que piden kernel propio
respaldos     servidor de respaldos (PBS) + replicacion entre nodos
media         el servidor de medios lee DIRECTO del pool, sin saltos
```

La prueba de que la decisión fue correcta no es que "corra": es que hoy puedo reiniciar el almacenamiento sin tirar una VM, y que un servicio pesado de disco (el media, los respaldos) no compite con la RAM de un NAS virtual.

## Lo que aprendí

- **Virtualiza el almacenamiento cuando tengas RAM y hosts de sobra.** Con una sola máquina y poca memoria, la capa de aislamiento solo cobra peaje.
- **ZFS vive de memoria.** Un ARC bien alimentado es lo que hace que se sienta rápido; quitarle RAM para dársela a un guest es quitarte el motor para ponerle una carrocería.
- **El orden de las capas decide el futuro.** Empezar con una appliance te limita; empezar con un hipervisor te deja crecer. Yo hice las dos y me quedé con la segunda.
- **Los discos mandan.** Cambiar de 2.5" a 3.5" HDD no fue un capricho estético: fue lo que hizo posible rearmar el almacenamiento y, con eso, replantear toda la arquitectura.
- **Los portátiles viejos no fueron un error.** Fueron la escuela. Lo único que hice fue reconocer cuándo se había acabado el curso.
- **Ninguna etapa fue desperdicio.** TrueNAS me enseño ZFS; Proxmox me enseño dónde vive ZFS de verdad, cuando el equipo es uno solo.

## Fuentes

- OpenZFS, documentación oficial (pools, vdevs, ARC, snapshots).
- Proxmox VE, documentación oficial (almacenamiento ZFS en el host, LXC y VMs).
- TrueNAS, documentación oficial (appliance y limitaciones de virtualización).
- Mi propia bitácora del homelab, reconstruida a mano: las fechas de la etapa 2 y 3 son aproximadas (2025, entre septiembre y noviembre); el orden de los hechos es el real.
