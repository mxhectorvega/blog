---
title: "Instalar una impresora local o de red en Arch Linux"
date: 2020-10-04T23:59:46-06:00
draft: false
tags: ["arch linux", "impresoras", "cups", "epson"]
categories: ["guias"]
summary: "Cómo dejar funcionando una impresora en Arch: CUPS, permisos de usuario, configurador gráfico, acceso remoto y el driver de una Epson EcoTank L3210."
---
Montar una impresora en Arch no es difícil, pero tiene su truco: hay que meter al usuario en los grupos correctos y usar el configurador gráfico que sí se lleva bien con las impresoras de red.

## Instalar CUPS y preparar permisos

```bash
sudo pacman -S cups --needed
sudo gpasswd -a $(whoami) sys
sudo gpasswd -a $(whoami) wheel
sudo gpasswd -a $(whoami) root
sudo gpasswd -a $(whoami) lp
```

## Configurador gráfico

El de siempre, `system-config-printer`, es el que menos problemas da con impresoras de red:

```bash
sudo pacman -S system-config-printer --needed
```

## Administrar en remoto

Si quieres entrar a la administración desde el navegador de otra máquina:

```bash
sudo cupsctl --remote-any
```

## Habilitar el servicio

```bash
sudo systemctl enable --now cups
```

## Driver de la impresora

Cada modelo necesita su driver. En mi caso una Epson EcoTank L3210, que está en AUR o en el repo Chaotic:

```
epson-inkjet-printer-202101w
```

Actualización de febrero 2025: para la L3210 terminé instalando el paquete clonado y compilado desde el repo:

```bash
git clone https://github.com/razein97/Epson-L3210-Arch-Driver
cd Epson-L3210-Arch-Driver
makepkg -si
```

Y este es el fix del filtro:

```bash
sudo ln -s /opt/epson-inkjet-printer-202101w/cups/lib/filter/epson_inkjet_printer_filter /usr/lib/cups/filter/epson_inkjet_printer_filter
```

**Nota:** si usas KDE Plasma, necesitas el paquete `print-manager` para gestionar las impresoras desde las preferencias del sistema.

En openSUSE el paquete equivalente es:

```bash
zypper in epson-inkjet-printer-escpr
```

**Ojo con los grupos:** agregar tu usuario al grupo `root` no hace falta para imprimir y es un riesgo de seguridad. Con `lp` (y a veces `sys`) suele bastar.
