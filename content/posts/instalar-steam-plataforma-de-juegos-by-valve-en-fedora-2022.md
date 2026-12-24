---
title: "Instalar Steam (plataforma de juegos by valve) en Fedora silverblue"
date: 2022-08-10T14:55:02-06:00
draft: true
tags: ["fedora", "terminal", "gnome", "juegos"]
categories: ["guias"]
summary: "Instalar STEAM (Plataforma de juegos by Valve) en Fedora SilverBlue 1. En un sistema actualizado ejecute las…"
---
1. En un sistema actualizado ejecute las siguientes líneas desde su terminal.

```
sudo rpm-ostree refresh-md
sudo rpm-ostree cleanup -m
rpm-ostree install steam-devices
flatpak -y install com.valvesoftware.Steam
```

2. Desde la tienda de aplicaciones Gnome (gnome-software) busque STEAM y seleccione en el listado de abajo, el complemento "Proton" (Wine mejorado por Valve), que mas se convenga a su hardware, ejemplo: "AMD Radeon 550" > "Proton 7 Comunity SDK", para graficas superiores podría usar Proton GE.

**NOTA:** Tiene que tener el repositorio flathub instalado, en caso de no tenerlo puede agregarlo con: `flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo`

![Instalar Steam (plataforma de juegos by valve) en Fedora silverblue](/images/telegram/photo_173@10-08-2022_14-55-02.jpg)
