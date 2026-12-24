---
title: "Habilitar los repositorios RPM Fusion en Fedora Silverblue"
date: 2020-12-17T17:33:49-06:00
draft: false
tags: ["fedora", "silverblue", "rpmfusion", "rpm-ostree"]
categories: ["guias"]
summary: "El comando para instalar RPM Fusion (free y nonfree) en Fedora Silverblue usando rpm-ostree."
---
## RPM Fusion en Silverblue

Fedora Silverblue no usa `dnf` para el sistema base, así que los repositorios de RPM Fusion se instalan con `rpm-ostree`:

```bash
sudo rpm-ostree install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
```

El `$(rpm -E %fedora)` toma automáticamente la versión de Fedora que tengas instalada, así que el mismo comando sirve en cualquier versión.

Después de instalarlos hay que reiniciar para que los cambios se apliquen.
