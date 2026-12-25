---
title: "El gaming y las maquinas virtuales: la caja que me salvo el equipo"
date: 2023-04-25T22:00:00-06:00
draft: false
tags: ["historia", "gaming", "libvirt", "qemu", "virtualizacion", "cronica"]
categories: ["homelab"]
summary: "Cuarta cronica: dejar de romper el sistema para probar cosas. El AMD 4700S, los emuladores y el salto a virtualizar con libvirt y QEMU/KVM. Fecha aproximada."
---

De todo lo que aprendí en esos años, hay una práctica que me cambió la forma de trabajar y que sigue siendo la base del homelab: **dejar de experimentar en el sistema que uso y empezar a experimentar dentro de una caja**.

## El detonante: quería jugar

Compré el **AMD Desktop Kit 4700S** —un equipo que me dio alegrías y dolores de cabeza por partes iguales, y que merece su propio capítulo—. Y ahí volví a lo de siempre: probar distribuciones. La diferencia es que esta vez ya había aprendido que **romper mi sistema de trabajo para probar algo es un mal negocio**.

## El salto: libvirt + QEMU/KVM

```text
antes  probar una distro = formatear, arriesgar, perder el dia
ahora  probar una distro = crear una maquina virtual
```

Con `libvirt` y `virt-manager` sobre **QEMU/KVM** empecé a hacer lo mismo de siempre —instalar, romper, aprender— pero **sin costo**. Esa caja de arena cambió la ecuación completa: podía tirar una máquina a la basura tranquilo y no perdía nada.

Y con eso llegó otra cosa: la virtualización dejó de ser "probar sistemas" y se volvió la forma de **correr servicios**. Hoy todo mi homelab es exactamente eso, llevado al extremo.

## Los emuladores

Ese equipo también era mi taller de emulación: **Nintendo Switch** y las consolas de siempre. Ahí aprendí a distinguir dos mundos que se confunden todo el tiempo:

- **emulador**: traduces una consola que no es tu hardware;
- **capa de compatibilidad**: corres el juego de otra plataforma sin emular consola.

Y aprendí lo que hoy digo siempre: el rendimiento de un emulador se mide, no se supone. La CPU manda, y la máquina que virtualiza bien no necesariamente emula bien.

## Lo que me quedó

```text
una caja de arena por sistema que pruebo        (higiene)
cada cosa medida antes y despues                (metodo)
el sistema de trabajo, intacto                  (paz mental)
y la idea que despues se volvio homelab: un equipo
  puede correr VARIOS servicios, no uno
```

## Ver también

- [Capitulo anterior: window managers, BlackArch y el distrohopping](/posts/window-managers-blackarch-distrohopping-cronica-2021/)
- [Capitulo siguiente: el primer servidor, un HP ProLiant regalado](/posts/primer-servidor-hp-proliant-nextcloud-cronica-2023/)
- [Abrir virt-manager sin sudo](/posts/abrir-qemu-virt-manager-gestor-de-maquinas-virtuales-co-2020/) — el detalle que todos sufren al empezar.
