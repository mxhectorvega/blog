---
title: "FreeBSD trabaja en un instalador gráfico y más novedades"
date: 2024-05-18T09:38:52-06:00
draft: false
tags: ["freebsd", "bhyve", "pkg", "audio", "escritorio"]
categories: ["guias"]
summary: "Audio con oss, gestión de VMs con vmstatedctl en bhyve y un backend de pkg para PackageKit: lo que trae el informe de estado de FreeBSD."
---
## Un instalador gráfico en camino

FreeBSD se está poniendo las pilas con la experiencia de escritorio. En el informe de estado del primer trimestre de 2024 aparecen varios frentes abiertos:

**1.** Se planea integrar la biblioteca oss, la utilidad de audio y la de administración de dispositivos Bluetooth, además de ampliar las capacidades del mezclador de audio y su biblioteca.

**2.** Bhyve suma un proceso `vmstated` en segundo plano para gestionar máquinas virtuales y configurar sus subsistemas de red y almacenamiento. Se añadió también la utilidad `vmstatedctl`, para manejar las VMs de forma parecida al comando `jail`.

**3.** Se desarrolla un backend de `pkg` compatible con PackageKit, lo que permitiría usar interfaces estándar como KDE Discover o GNOME Software Center para administrar paquetes en FreeBSD.

El informe completo, con 21 entradas, está aquí:

[🔗 Primer informe de estado de 2024, con 21 entradas.](https://www.freebsd.org/status/report-2024-01-2024-03/)

*Actualizado (2026): este informe corresponde al primer trimestre de 2024. FreeBSD publica informes de estado cada trimestre, así que conviene revisar los más recientes en el sitio oficial para ver en qué quedaron estos proyectos.*

![FreeBSD trabaja en un instalador gráfico y más novedades](/images/telegram/photo_251@18-05-2024_09-38-52.jpg)
