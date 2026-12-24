---
title: "Script automatizado para instalar Arch Linux con Btrfs"
date: 2021-09-21T18:55:58-06:00
draft: false
tags: ["archlinux", "btrfs", "script", "instalacion", "guia"]
categories: ["guias"]
summary: "Guía para usar el script archmx que instala Arch Linux con Btrfs de forma automatizada."
---
## Requisitos previos

Inicia tu equipo con el LiveUSB de Arch Linux en modo UEFI o BIOS. Luego configura la distribución del teclado:

```bash
loadkeys es
```

Puedes usar `la-latin1`, `es`, `en`, `us` según tu teclado.

## Ejecutar el script de instalación

Ejecuta el script automatizado:

```bash
bash <(curl -L is.gd/archmx)
```

El script te pedirá los siguientes datos:

1. Selecciona la unidad donde se instalará (ejemplo: `/dev/sdx`).
2. Ingresa una contraseña para root.
3. Ingresa un nombre de usuario estándar.
4. Ingresa una contraseña para ese usuario.
5. Ingresa un nombre para el equipo.
6. Ingresa la localización del idioma (ejemplo: `es_MX.UTF-8` o `es_AR.UTF-8`).

## Configuración post-instalación

Después de la instalación, para cargar las configuraciones de Kitty, Ranger, Neovim, ZSH y un gestor de extensiones para GNOME, ejecuta:

```bash
bash <(curl -L is.gd/dotsmx)
```

**Créditos:** [youtube.com/mxhectorvega](http://youtube.com/mxhectorvega)

![Script automatizado para instalar Arch Linux con Btrfs](/images/telegram/photo_81@21-09-2021_18-55-58.jpg)
