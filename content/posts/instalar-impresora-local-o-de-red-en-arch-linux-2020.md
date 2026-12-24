---
title: "Instalar impresora local o de red en Arch Linux"
date: 2020-10-04T23:59:46-06:00
draft: true
tags: ["arch", "terminal", "kde", "redes", "impresora"]
categories: ["guias"]
summary: "INSTALAR IMPRESORA LOCAL O DE RED EN ARCH LINUX Instalar el software necesario: shell sudo pacman -S cups --needed…"
---
Instalar el software necesario:

```shell
sudo pacman -S cups --needed
sudo gpasswd -a $(whoami) sys
sudo gpasswd -a $(whoami) wheel
sudo gpasswd -a $(whoami) root
sudo gpasswd -a $(whoami) lp
```

Instalar el admnistrador GUI de impresoras (que no da errores con impresoras de red):

```shell
sudo pacman -S system-config-printer --needed
```

En caso de querer administrar la impresora de red via remota, debe habilitar el acceso desde el navegador:

```shell
sudo cupsctl --remote-any
```

Habilitar e Iniciar los servicios de impresoras:

```shell
sudo systemctl enable --now cups
```

Instala el driver de la impresora, ejemplo "Epson Series L575-L3210" (ecotank), desde el repositorio AUR o CHAOTIC:

```
epson-inkjet-printer-202101w
```

Actualización febrero 2025 instalar el paquete solo clonado y compilado de impresora Epson L3210:

```shell
git clone https://github.com/razein97/Epson-L3210-Arch-Driver
cd Epson-L3210-Arch-Driver
makepkg -si
```

esto ultimo es el fix filter:

```shell
sudo ln -s /opt/epson-inkjet-printer-202101w/cups/lib/filter/epson_inkjet_printer_filter /usr/lib/cups/filter/epson_inkjet_printer_filter
```

**NOTA:** si esta usando el entorno de escritorio KDE Plasma, debe tener el paquete instalado `print-manager` para poder gestional las impresoras dentro de preferencias del sistema.

OPENSUSE: `zypper in epson-inkjet-printer-escpr`
