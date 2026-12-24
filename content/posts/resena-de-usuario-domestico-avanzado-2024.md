---
title: "Migrar de Arch Linux a Aeon Desktop: mi experiencia"
date: 2024-08-01T10:26:42-06:00
draft: false
tags: ["linux", "opensuse", "aeon", "arch linux", "sistema inmutable"]
categories: ["guias"]
summary: "Un archero de años cuenta por qué Aeon Desktop (openSUSE) le robó la atención: actualizaciones atómicas automáticas, Btrfs, ZRAM e instalador simple, y su plan para dejar Docker por Podman."
---
## De Arch Linux a Aeon Desktop

Soy archero desde 2020 y no lo niego: en su momento también usé Fedora como segunda distro y le di una oportunidad a Debian, pero ninguna me terminó de convencer. Siempre les faltaba esa vuelta de tuerca en simplicidad, optimización, compatibilidad de controladores y mejoras de rendimiento.

Aeon Desktop (la distro de openSUSE) me robó la atención después de ver un vídeo de Eduardo Medina, youtuber y editor del blog MuyLinux, donde daba un breve resumen de esta distribución.

Así que decidí probarla. Tiene algo muy particular: las actualizaciones son atómicas y automáticas, es decir, no requieren intervención del usuario ni por terminal ni desde el gestor de software gráfico, lo que te deja centrado en tus actividades. Además está muy bien lograda en rendimiento:

- ZRAM activado por defecto.
- Btrfs como sistema de archivos.
- Un instalador verdaderamente simple (nada de Calamares ni Anaconda).
- Se puede restaurar el sistema desde el propio instalador sin perder los datos del usuario.
- Instalación persistente de paquetes en el sistema inmutable de forma sencilla.
- Compatibilidad con impresoras plug and play.
- Cifrado de almacenamiento incluido.

Actualmente estoy aprendiendo Podman para dejar atrás Docker y poder completar al 100% la migración de Arch Linux a openSUSE en todos mis equipos portátiles y de escritorio.

**Nota:** el desarrollador es partidario de no aplicar temas ni iconos, en apoyo a los demás desarrolladores de GNOME.
