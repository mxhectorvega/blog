---
title: "Migrar servidores de Linux a FreeBSD con bhyve: una anécdota"
date: 2023-03-19T17:59:13-06:00
draft: false
tags: ["FreeBSD", "bhyve", "migración", "servidores", "contenedores"]
categories: ["guias"]
summary: "Crónica de una migración real de servidores Linux a FreeBSD usando bhyve, con la sensación de que sí era mejor, pero faltaba probarlo."
---
## El punto de partida

Me topé con una serie de artículos que cuentan cómo migraron varios servidores de Linux a FreeBSD sin morir en el intento. La conclusión del autor es honesta: “sí era mejor, pero no lo había probado”.

## bhyve, el hipervisor de FreeBSD

bhyve es el hipervisor y administrador de máquinas virtuales que viene con FreeBSD. Si vienes de Linux, piensa en algo así como KVM/QEMU, pero integrado al sistema base y con su propia filosofía.

## La fuente

Puedes leer la tercera parte de la serie aquí: [it-notes.dragas.net/2023/03/14/how-we-are-migrating-many-of-our-servers-from-linux-to-freebsd-part-3](it-notes.dragas.net/2023/03/14/how-we-are-migrating-many-of-our-servers-from-linux-to-freebsd-part-3)

## Mi impresión

No es una guía paso a paso, sino una narrativa de migración. Vale la pena si estás considerando FreeBSD para virtualización o contenedores y quieres ver experiencias reales antes de lanzarte.

#contenedores

![Migrar servidores de Linux a FreeBSD con bhyve: una anécdota](/images/telegram/photo_210@19-03-2023_17-59-13.jpg)
