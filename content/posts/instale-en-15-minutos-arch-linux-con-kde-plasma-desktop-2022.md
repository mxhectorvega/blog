---
title: "Instale en 15 minutos Arch Linux con KDE plasma desktop minimal o lite como le quiera"
date: 2022-02-15T11:39:28-06:00
draft: true
tags: ["arch", "kde", "wayland"]
categories: ["guias"]
summary: "INSTALE EN 15 MINUTOS ARCHLINUX CON KDE PLASMA DESKTOP MINIMAL O LITE COMO LE QUIERA DECIR XD 1. Desde el Live.iso…"
---
1.** Desde el Live.iso de la version mas reciente de ArchLinux modifique las descargas simultaneas para que sea muy mas veloz.
nano /etc/pacman.conf

**2.** Edite la linea #ParalellDownload = 5, descomentando y cambiando el 5 por 50 xD

**3.** ejecute archinstall e instale los paquetes adicionales siguientes:

```
pacman -S plasma dolphin konsole sddm
```

**Nota:** depende de la velocidad de la conexión, también no olvide activar el SSDM: 

```
systemctl enable --now sddm
```

Si quiere activar la sesión wayland:

```
sudo pacman -S plasma-wayland-session
```

![Instale en 15 minutos Arch Linux con KDE plasma desktop minimal o lite como le quiera](/images/telegram/photo_127@15-02-2022_11-39-28.jpg)
