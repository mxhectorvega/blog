---
title: "Correrir error de plugins avances mask de OBS"
date: 2026-03-19T16:40:27-06:00
draft: true
tags: ["arch", "terminal", "video", "git"]
categories: ["guias"]
summary: "CORRERIR ERROR DE PLUGINS AVANCES MASK DE OBS Fix directo en el PKGBUILD: nano…"
---
Fix directo en el PKGBUILD:

```
nano ~/.cache/paru/clone/obs-advanced-masks/PKGBUILD
```

Justo antes de la función `build()` agrega este texto:

```shell
prepare() {
  cd "$srcdir/obs-advanced-masks-1.5.4"
  # Corrige el error de const en obs-utils.c
  sed -i 's/char \*pos = strrchr(file_name, \x27\/\x27);/const char *pos = strrchr(file_name, \x27\/\x27);/' src/obs-utils.c
}
```

Después esto: 

```shell
makepkg -si
```

**Paquete:** [https://aur.archlinux.org/obs-advanced-masks.git](https://aur.archlinux.org/obs-advanced-masks.git)
