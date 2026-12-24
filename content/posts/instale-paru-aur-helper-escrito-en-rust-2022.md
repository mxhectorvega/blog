---
title: "Instala paru, el helper de AUR escrito en Rust"
date: 2022-04-25T20:49:13-06:00
draft: false
tags: ["arch", "linux", "aur", "paru"]
categories: ["guias"]
summary: "Instalación de paru en una sola línea usando el paquete precompilado paru-bin, más el ajuste de BottomUp en su configuración."
---
`paru` es un helper de AUR escrito en Rust, y con el paquete `paru-bin` te ahorras compilarlo. Todo se resuelve en una sola línea:

## Instalación

```bash
cd ; git clone https://aur.archlinux.org/paru-bin.git ; cd paru-bin ; makepkg -si --noconfirm ; cd ; rm -rf paru-bin

sudo sed -i "s/#BottomUp/BottomUp/g" /etc/paru.conf
```

El primer comando clona el paquete, lo compila e instala, y después borra la carpeta temporal. El segundo descomenta la opción `BottomUp` en `/etc/paru.conf`, que cambia el orden en que se muestran los resultados de búsqueda.

Con eso ya puedes usar `paru` como reemplazo de `pacman -S` para los paquetes de AUR.
