---
title: "Cómo resetear Fedora Silverblue y dejarlo como recién instalado"
date: 2022-08-25T20:32:23-06:00
draft: false
tags: ["fedora", "silverblue", "rpm-ostree"]
categories: ["guias"]
summary: "Con rpm-ostree reset borras todo lo instalado por rpm, incluidos RPM Fusion, y conservas tus flatpaks."
---
## Deja tu Silverblue como recién instalado

Si ya llenaste de capas tu **Fedora Silverblue** y quieres volver al estado limpio, este comando es la solución:

```bash
rpm-ostree reset
```

Quita todos los programas instalados por rpm, incluidos los repos de RPM Fusion y cualquier override. Lo único que conserva son los flatpaks, así que no pierdes tus apps del día a día.
