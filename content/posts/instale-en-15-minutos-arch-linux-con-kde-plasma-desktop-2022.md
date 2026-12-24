---
title: "Instalar Arch Linux con KDE Plasma en 15 minutos"
date: 2022-02-15T11:39:28-06:00
draft: false
tags: ["arch linux", "kde plasma", "instalación", "archinstall", "sddm"]
categories: ["guias"]
summary: "Instalación rápida de Arch con archinstall y un Plasma minimalista: activar descargas en paralelo, paquetes extra y habilitar SDDM."
---
## Antes de empezar

Desde el Live ISO de la versión más reciente de Arch, abre el archivo de configuración de pacman y activa las descargas simultáneas para que todo baje mucho más rápido:

```bash
nano /etc/pacman.conf
```

Busca la línea `#ParallelDownloads = 5`, descoméntala y cámbiale el número (yo le pongo 50, porque puedo).

## Instalación

Ejecuta `archinstall` y, en paquetes adicionales, instala lo siguiente:

```bash
pacman -S plasma dolphin konsole sddm
```

**Nota:** el tiempo total depende de la velocidad de tu conexión. Tampoco olvides habilitar SDDM:

```bash
systemctl enable --now sddm
```

Si quieres activar la sesión Wayland:

```bash
sudo pacman -S plasma-wayland-session
```

*Actualizado (2026): `ParallelDownloads` ya viene activado por defecto en pacman 6.1 y posteriores, así que ese paso es opcional. El paquete `plasma-wayland-session` ya no existe: desde Plasma 6 la sesión Wayland es la opción predeterminada y no hay que instalar nada extra. Además, `archinstall` ya incluye un perfil de KDE Plasma que hace casi todo esto solo.*

![Instalar Arch Linux con KDE Plasma en 15 minutos](/images/telegram/photo_127@15-02-2022_11-39-28.jpg)
