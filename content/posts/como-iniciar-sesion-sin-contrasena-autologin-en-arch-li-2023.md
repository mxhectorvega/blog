---
title: "Como iniciar sesión sin contraseña (autologin) en Arch Linux puro y duro."
date: 2023-03-31T14:28:55-06:00
draft: true
tags: ["arch", "terminal"]
categories: ["guias"]
summary: "COMO INICIAR SESIÓN SIN CONTRASEÑA (AUTOLOGIN) EN ARCHLINUX PURO Y DURO. Mala o buena practica según el objetivo?…"
---
*Mala o buena practica según el objetivo?*

Editar con permisos de súper usuario:

```
sudo systemctl edit getty@tty1
```

o en su defecto:

```
nano /etc/systemd/system/getty@tty1.service.d
```

Agregar las siguientes lineas y guardar cambios:

```
[Service]
ExecStart=
ExecStart=-/sbin/agetty -o '-p -f -- \\u' --noclear --autologin tu_usuario %I $TERM
```

Si quiere ejecutar un entorno de escritorio o gestor de ventanas automáticamente después del login, solo agregue lo siguiente al archivo .bash_profile ejemplo:

```
if [[ -z $DISPLAY ]] && [[ $(tty) = /dev/tty1 ]]; then
    exec wayfire
fi
```

**NOTA:** [mxhectorvega.ml](mxhectorvega.ml)

![Como iniciar sesión sin contraseña (autologin) en Arch Linux puro y duro.](/images/telegram/photo_213@31-03-2023_14-28-55.jpg)
