---
title: "Cómo activar el resaltado de sintaxis de nano en GNU/Linux"
date: 2023-11-17T19:04:07-06:00
draft: false
tags: ["linux", "nano", "terminal", "configuracion"]
categories: ["guias"]
summary: "Activa los colores de nano descomentando el include de /usr/share/nano en /etc/nanorc."
---
nano es mi editor de cabecera para retoques rápidos en la terminal, pero de fábrica viene sin resaltado de sintaxis: todo se ve del mismo color y seguir un script largo se vuelve incómodo. Se arregla en un minuto editando el archivo de configuración global.

## Editar la configuración

Abre el archivo con permisos de superusuario:

```bash
sudo nano /etc/nanorc
```

## Descomentar el include

Busca la línea que carga los archivos de sintaxis y quítale el `#` del inicio:

```bash
include "/usr/share/nano/*.nanorc"
```

Guarda con `Ctrl+O`, sal con `Ctrl+X` y abre cualquier archivo de código: deberías ver colores.

## Alternativa sin tocar el sistema

Si no quieres editar la configuración global, pon esa misma línea en `~/.nanorc` y el efecto será solo para tu usuario.

![Cómo activar el resaltado de sintaxis de nano en GNU/Linux](/images/telegram/photo_236@17-11-2023_19-04-07.jpg)
