---
title: "Cron y crontab: tareas programadas en Linux"
date: 2022-12-30T17:21:47-06:00
draft: false
tags: ["Linux", "cron", "crontab", "systemd"]
categories: ["guias"]
summary: "Guía básica para usar cron y crontab en Linux: activar cronie, programar tareas al arranque y ejecutar scripts recurrentes."
---
## Qué es cron

Cron es un demonio que ejecuta procesos o scripts a intervalos regulares: cada minuto, día, semana o mes. Las tareas y sus horarios se definen en el archivo crontab. En Arch y derivados, el paquete que lo provee es **cronie**.

Para activar el demonio y que se ejecute siempre en segundo plano:

```bash
sudo systemctl enable --now cronie
```

## Tareas al arranque

Puedes agregar tareas editando `/etc/crontab`. Por ejemplo, para levantar un contenedor de Podman al inicio del sistema:

```bash
@reboot root /usr/bin/podman start mi-contenedor
```

## Tareas recurrentes

También sirve para tareas periódicas, como actualizar tu IP pública en un servicio DNS:

```bash
crontab -e
```

Y dentro del crontab:

```bash
*/5 * * * * ~/duckdns/duck.sh >/dev/null 2>&1
```

En este caso, el script se ejecuta cada 5 minutos.

## Editor por defecto

Por defecto, el editor es `vi`, pero puedes cambiarlo con:

```bash
sudo ln -s /usr/bin/vim /usr/bin/vi
```

O, si prefieres usar nano solo para esa edición:

```bash
sudo EDITOR=nano crontab -e
```

**Fuente:** [wiki.archlinux.org/title/Cron](wiki.archlinux.org/title/Cron)

![Cron y crontab: tareas programadas en Linux](/images/telegram/photo_201@30-12-2022_17-21-47.jpg)
