---
title: "Corregir el error de Advanced Masks en OBS"
date: 2026-03-19T16:40:27-06:00
draft: false
tags: ["arch linux", "obs", "aur", "compilación"]
categories: ["guias"]
summary: "Ajuste rápido en el PKGBUILD de obs-advanced-masks para compilar sin el error de const en obs-utils.c."
---
## Contexto
Me topé con un fallo de compilación en el plugin Advanced Masks de OBS. El problema venía de una declaración `const` en `src/obs-utils.c`. La solución fue editar el PKGBUILD de AUR y añadir un `prepare()` que aplica un `sed` antes de compilar.

## Editar el PKGBUILD
```bash
nano ~/.cache/paru/clone/obs-advanced-masks/PKGBUILD
```

Justo antes de `build()`, agrega:

```bash
prepare() {
  cd "$srcdir/obs-advanced-masks-1.5.4"
  # Corrige el error de const en obs-utils.c
  sed -i 's/char \*pos = strrchr(file_name, \x27\/\x27);/const char *pos = strrchr(file_name, \x27\/\x27);/' src/obs-utils.c
}
```

## Compilar e instalar
```bash
makepkg -si
```

Paquete: [https://aur.archlinux.org/obs-advanced-masks.git](https://aur.archlinux.org/obs-advanced-masks.git)

*Nota: el parche está pensado para la versión 1.5.4. Si el PKGBUILD ya cambió, revisa la ruta y el nombre del directorio antes de aplicarlo.*
