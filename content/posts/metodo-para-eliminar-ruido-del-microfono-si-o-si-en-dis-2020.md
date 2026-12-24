---
title: "Método para eliminar el ruido del micrófono en Linux"
date: 2020-12-10T20:08:06-06:00
draft: false
tags: ["linux", "audio", "pulseaudio", "pipewire", "microfono"]
categories: ["guias"]
summary: "Cómo quitar el ruido de fondo del micrófono en Linux, tanto en equipos con PulseAudio como con PipeWire."
---
## El problema

El ruido de fondo del micrófono es de esas cosas que arruinan una grabación o una llamada. Aquí va el método que a mí me funcionó para eliminarlo en Linux.

## Si usas PulseAudio

Editamos el archivo:

```bash
sudo nano /etc/pulse/default.pa
```

Agregamos estas dos líneas al final:

```
load-module module-echo-cancel source_name=noiseless
set-default-source noiseless
```

Aplicamos los cambios:

```bash
pulseaudio -k
```

**Nota:** después de todo esto conviene reiniciar el equipo.

## Si usas PipeWire

Hoy la mayoría de las distribuciones ya traen PipeWire, así que el archivo de PulseAudio puede no existir o no tener efecto. En ese caso creamos un archivo de configuración para `pipewire-pulse`:

```bash
mkdir -p ~/.config/pipewire/pipewire-pulse.conf.d
nano ~/.config/pipewire/pipewire-pulse.conf.d/echo-cancel.conf
```

Con este contenido:

```
pulse.cmd = [
    { cmd = "load-module" args = "module-echo-cancel source_name=noiseless" }
]
```

Reiniciamos los servicios de audio:

```bash
systemctl --user restart pipewire pipewire-pulse wireplumber
```

Y dejamos la fuente sin ruido como predeterminada:

```bash
pactl set-default-source noiseless
```

*Actualizado (2026): el método original con `/etc/pulse/default.pa` sigue sirviendo en equipos que aún usan PulseAudio, pero en la mayoría de distribuciones actuales el audio lo maneja PipeWire, así que agregué la variante correspondiente.*
