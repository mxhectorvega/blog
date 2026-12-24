---
title: "Instalar Arch Linux con archinstall, el instalador TUI"
date: 2022-04-01T21:11:12-06:00
draft: false
tags: ["arch linux", "archinstall", "instalación"]
categories: ["guias"]
summary: "Cómo usar archinstall, el instalador guiado de Arch Linux, desde el live ISO sin clonar ni compilar nada."
---
archinstall es el instalador guiado (TUI) que viene con la ISO de Arch Linux. Hoy ya está en los repositorios oficiales, así que no necesitas clonar nada desde GitHub ni compilarlo a mano.

## Instalarlo desde el live ISO

Arranca el live ISO, actualiza los repositorios e instala el paquete:

```bash
pacman -Sy archinstall
```

## Ejecutarlo

```bash
archinstall
```

Y sigue el asistente paso a paso. Si quieres la versión de desarrollo más reciente puedes clonar el repositorio, pero para la mayoría de los casos el paquete oficial es más que suficiente.

*Actualizado (2026): el método antiguo de clonar el repo y hacer `git checkout v2.4.0.rc2` quedó obsoleto. archinstall ya está en los repos oficiales y va por la versión 3.x; basta con `pacman -S archinstall`.*

![Instalar Arch Linux con archinstall, el instalador TUI](/images/telegram/photo_141@01-04-2022_21-11-12.jpg)
