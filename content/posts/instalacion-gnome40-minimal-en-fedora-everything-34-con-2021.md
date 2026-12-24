---
title: "Instalación gnome40 minimal en Fedora everything 34 consumiendo 500mb"
date: 2021-04-27T23:10:38-06:00
draft: true
tags: ["fedora", "terminal", "gnome", "virtualizacion", "redes"]
categories: ["guias"]
summary: "INSTALACIÓN GNOME40 MINIMAL EN FEDORA EVERYTHING 34 CONSUMIENDO 500MB ● Descargar la .iso mas actual de Fedora…"
---
● Descargar la .iso mas actual de Fedora Everything [https://alt.fedoraproject.org](https://alt.fedoraproject.org)

● Preparar en una USB para colorar ahí dentro el SO.

● El modo de instalación es gráfico por lo que deberá seleccionar una instalación personalizada para Usted, en caso de instalarlo en una VM deberá de seleccionar en la seccion Software adicional [X] Agentes invitados.

● Después de finalizar la instalación debe de instalar los paquetes básicos de compatibilidad antes de instalar el entorno de escritorio:

```
sudo dnf install @base-x
sudo dnf groupinstall multimedia
sudo dnf groupinstall hardware-support
```

●  Ahora instalara el entorno de escritorio en este caso Gnome40 minimal:

```
sudo dnf install gdm gnome-session gnome-shell gnome-
control-center gnome-software gnome-terminal nautilus
```

● Después tendrá que activar el inicio de sesión gnome:

```
sudo systemctl set-default graphical.target
```

● Los repositorios **Testing, Fusion y Privativos** puede activarlos via terminal o desde la config en la misma tienda de software Gnome:

● Debe tomar en cuenta que también de la misma manera del punto anterior se puede agregar repositorios Flatpak Estables y Betas ya que Fedora Everything 34 viene listo para poder instalar esos paquetes (en caso de que así lo decida).

**NOTA:** Normalmente estas instalaciones se hacen con cable de red ya que no se cuenta de primera mano los drivers de wifi en caso de ser un computador portátil (en caso de que detectase los drivers de su wifi de manera automática tendrá que instalar el paquete nmtui para la gestión de las redes inalambricas).

**CREDITOS:** @darch7 @mxhectorvega
