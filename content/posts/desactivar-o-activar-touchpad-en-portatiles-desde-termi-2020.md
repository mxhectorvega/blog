---
title: "Activar y desactivar el touchpad desde la terminal"
date: 2020-10-05T00:26:04-06:00
draft: false
tags: ["arch linux", "touchpad", "psmouse", "terminal"]
categories: ["guias"]
summary: "Cómo quitar y volver a cargar el módulo psmouse para apagar el touchpad, y cómo hacerlo permanente."
---
A veces el touchpad estorba más de lo que ayuda (sobre todo al escribir). Se puede apagar y encender desde la terminal recargando el módulo `psmouse`.

## Desactivar el touchpad

```bash
sudo modprobe -r psmouse
```

## Volver a activarlo

```bash
sudo modprobe psmouse
```

## Hacerlo permanente

Crea (o edita) el archivo de blacklist:

```bash
sudo vim /etc/modprobe.d/blacklist.conf
```

Y agrega la línea:

```bash
blacklist psmouse
```

Si usas un gestor de ventanas, vale la pena ligar estos comandos a un atajo para alternar el touchpad sin escribir nada.
