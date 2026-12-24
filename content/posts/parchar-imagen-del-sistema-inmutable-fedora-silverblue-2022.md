---
title: "Parchear Fedora Silverblue para que los paquetes persistan"
date: 2022-08-10T14:55:08-06:00
draft: false
tags: ["fedora silverblue", "rpm-ostree", "paquetes", "sistema inmutable"]
categories: ["guias"]
summary: "Con rpm-ostree install --apply-live los paquetes se aplican en caliente y quedan persistentes en la imagen inmutable de Silverblue."
---
## El truco

En Fedora Silverblue los paquetes que instalas con `rpm-ostree` normalmente necesitan un reinicio para aplicarse. Con `--apply-live` se aplican en caliente, sin reiniciar, y además quedan persistentes en la imagen del sistema.

```bash
rpm-ostree install --apply-live "nombre de los paquetes"
```

Así los paquetes sobreviven a las actualizaciones de la imagen inmutable.
