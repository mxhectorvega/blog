---
title: "Cambiar GNOME Terminal por Tilix en Silverblue"
date: 2020-12-02T18:41:32-06:00
draft: false
tags: ["fedora", "silverblue", "tilix", "terminal", "rpm-ostree"]
categories: ["guias"]
summary: "Cómo quitar el terminal por defecto e instalar Tilix en Fedora Silverblue usando rpm-ostree, con la actualización para versiones recientes."
---
## Cambiar el terminal por defecto

En Silverblue el sistema es inmutable, así que no se instalan paquetes con dnf: hay que usar rpm-ostree para quitar y añadir cosas de la imagen del sistema. Si quieres cambiar el terminal que viene por defecto por Tilix, el procedimiento es quitar uno y añadir el otro:

```bash
rpm-ostree override remove gnome-terminal gnome-terminal-nautilus
rpm-ostree install tilix tilix-nautilus
```

Después hay que reiniciar para que los cambios se apliquen.

*Actualizado (2026): en las versiones recientes de Fedora Silverblue el terminal por defecto ya no es gnome-terminal sino gnome-console (kgx), así que el paquete a eliminar cambia:*

```bash
rpm-ostree override remove gnome-console
rpm-ostree install tilix tilix-nautilus
```

*Antes de tocar nada, comprueba con `rpm-ostree status` qué terminal trae tu imagen.*
