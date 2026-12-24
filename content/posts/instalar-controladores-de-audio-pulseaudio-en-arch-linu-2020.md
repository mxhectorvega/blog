---
title: "Configurar el audio en Arch Linux con PipeWire"
date: 2020-10-05T00:08:41-06:00
draft: false
tags: ["linux", "arch", "audio", "pipewire", "guia"]
categories: ["guias"]
summary: "La guía original instalaba PulseAudio; en 2026 el stack por defecto es PipeWire, con compatibilidad para apps que aún lo esperan."
---
## El contexto cambió

Esta entrada era de 2020, cuando en Arch se instalaba PulseAudio a mano. En 2026 Arch ya trae PipeWire como servidor de audio por defecto y PulseAudio quedó como legado. La buena noticia: `pipewire-pulse` da compatibilidad con las aplicaciones que todavía hablan PulseAudio, así que no pierdes nada.

## Instalación

El comando original solo listaba los paquetes, sin `pacman`. Así queda completo:

```bash
sudo pacman -S --needed pipewire pipewire-alsa pipewire-pulse pipewire-jack wireplumber
```

`wireplumber` es el manejador de sesiones; sin él, PipeWire arranca pero no enruta nada.

## Activar los servicios de usuario

```bash
systemctl --user enable --now pipewire pipewire-pulse wireplumber
```

## Reiniciar

Como decía la nota original, hay que reiniciar (o al menos cerrar sesión) para que todo tome. Para comprobar que quedó bien:

```bash
systemctl --user status pipewire
```

Y si necesitas un mezclador gráfico:

```bash
sudo pacman -S pavucontrol
```

*Actualizado (2026): se reemplazó PulseAudio por PipeWire, que es el stack de audio por defecto en Arch Linux; se añadió `sudo pacman -S` al comando de instalación y los servicios de usuario correspondientes.*
