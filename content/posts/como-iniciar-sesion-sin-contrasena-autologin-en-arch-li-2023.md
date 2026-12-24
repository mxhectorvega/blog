---
title: "Cómo activar el autologin en Arch Linux sin contraseña"
date: 2023-03-31T14:28:55-06:00
draft: false
tags: ["arch linux", "systemd", "autologin", "getty", "wayfire"]
categories: ["guias"]
summary: "Editar el servicio getty@tty1 con systemd para entrar automáticamente a la sesión y, si quieres, lanzar el entorno gráfico al iniciar."
---
## ¿Mala o buena práctica?

Depende del objetivo: en un equipo personal es comodísimo, en uno compartido es un riesgo.

## Editar el servicio

Con permisos de superusuario:

```bash
sudo systemctl edit getty@tty1
```

o directamente sobre el archivo de override:

```bash
sudo nano /etc/systemd/system/getty@tty1.service.d/override.conf
```

Agrega estas líneas y guarda los cambios:

```ini
[Service]
ExecStart=
ExecStart=-/sbin/agetty -o '-p -f -- \\u' --noclear --autologin tu_usuario %I $TERM
```

## Lanzar el entorno gráfico al iniciar sesión

Si quieres que el entorno de escritorio o el gestor de ventanas arranque solo después del login, agrega esto a tu `.bash_profile` (el ejemplo usa wayfire):

```bash
if [[ -z $DISPLAY ]] && [[ $(tty) = /dev/tty1 ]]; then
    exec wayfire
fi
```

**Nota:** [mxhectorvega.ml](https://mxhectorvega.ml)

*Actualizado (2026): el método con `systemctl edit getty@tty1` sigue siendo el vigente en Arch Linux; solo corregí la ruta del archivo de override, a la que le faltaba el nombre del archivo.*

![Cómo activar el autologin en Arch Linux sin contraseña](/images/telegram/photo_213@31-03-2023_14-28-55.jpg)
