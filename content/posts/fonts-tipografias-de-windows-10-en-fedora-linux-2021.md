---
title: "Tipografías de Windows 10 en Fedora Linux"
date: 2021-04-26T20:52:52-06:00
draft: false
tags: ["fedora", "fuentes", "tipografías", "linux"]
categories: ["guias"]
summary: "Clonar un repo con las fuentes más usadas de Windows 10 e instalarlas en Fedora, con el paso extra para refrescar la caché."
---
## Fuentes de Windows 10 en Fedora

Clona el repositorio con las tipografías más usadas en Windows 10:

```bash
git clone https://github.com/mxhectorvega/FontsWin10
```

Copia las fuentes al directorio `~/.local/share/fonts`:

```bash
cp -R Descargas/FontsWin10/* ~/.local/share/fonts
```

Si el directorio no existe, créalo primero:

```bash
mkdir -p ~/.local/share/fonts
```

**Nota:** puedes saltarte el paso de copiar y agregarlas con Font Manager (opcional).

*Actualizado (2026): después de copiar las fuentes conviene refrescar la caché con `fc-cache -f -v` para que el sistema las detecte sin reiniciar.*

![Tipografías de Windows 10 en Fedora Linux](/images/telegram/photo_45@26-04-2021_20-52-52.jpg)
