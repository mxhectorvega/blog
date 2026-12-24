---
title: "libxft-bgra y el AUR caído: qué hacer (y por qué ya no lo necesitas)"
date: 2020-10-04T23:45:54-06:00
draft: false
tags: ["arch linux", "aur", "libxft", "dwm"]
categories: ["guias"]
summary: "Los pasos de antes para instalar libxft-bgra a mano cuando el AUR no responde, y la razón por la que hoy ya no hace falta."
---
## El contexto

`libxft-bgra` era un parche de libXft para mostrar emojis a color en gestores como dwm o st. Se instalaba desde el AUR y, cuando el AUR estaba en mantenimiento, había que compilarlo a mano.

## Los pasos de entonces

1. Clona el repositorio:

```bash
git clone https://github.com/mxhectorvega/fix
```

2. Entra al directorio:

```bash
cd fix
```

3. Instala el paquete compilado:

```bash
sudo pacman -U <nombre-del-archivo>.pkg.tar.zst
```

4. Reinicia para aplicar los cambios.

*Actualizado (2026): ya no necesitas `libxft-bgra`. El parche bgra se integró en libXft 2.3.5 y posteriores, así que basta con el paquete oficial:*

```bash
sudo pacman -S libxft
```

*El paquete del AUR quedó obsoleto. El enlace al repositorio personal se conserva tal cual, pero puede que ya no exista.*
