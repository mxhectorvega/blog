---
title: "Instalar Steam en Fedora Silverblue con Flatpak y Proton"
date: 2022-08-10T14:55:02-06:00
draft: false
tags: ["steam", "fedora silverblue", "flatpak", "proton", "videojuegos"]
categories: ["guias"]
summary: "Pasos para dejar Steam funcionando en Fedora Silverblue: steam-devices con rpm-ostree, el Flatpak de Valve y el complemento Proton adecuado para tu GPU."
---
## Antes de empezar

Ten el sistema actualizado y a mano la terminal. Todo lo demás se hace desde ahí.

## 1. Prepara rpm-ostree y el Flatpak de Steam

```bash
sudo rpm-ostree refresh-md
sudo rpm-ostree cleanup -m
rpm-ostree install steam-devices
flatpak -y install com.valvesoftware.Steam
```

## 2. Elige tu versión de Proton

Desde GNOME Software busca **Steam** y, en el listado de abajo, selecciona el complemento **Proton** (el Wine mejorado por Valve) que mejor le vaya a tu hardware. Por ejemplo, para una AMD Radeon 550, "Proton 7 Community SDK"; para gráficas más potentes, Proton GE.

**Nota:** necesitas tener el repositorio Flathub. Si no lo tienes, agrégalo con:

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

*Actualizado (2026): Proton 7 Community SDK ya es antiguo. Hoy lo habitual es usar Proton 9/10, Proton Experimental o Proton GE según tu GPU. El resto del flujo (steam-devices + Flatpak de Steam) sigue vigente.*

![Instalar Steam en Fedora Silverblue con Flatpak y Proton](/images/telegram/photo_173@10-08-2022_14-55-02.jpg)
