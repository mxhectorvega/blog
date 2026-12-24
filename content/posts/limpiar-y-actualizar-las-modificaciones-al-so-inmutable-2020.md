---
title: "Limpiar y actualizar las capas de Fedora Silverblue"
date: 2020-12-02T18:45:29-06:00
draft: false
tags: ["fedora", "silverblue", "rpm-ostree", "linux"]
categories: ["guias"]
summary: "Cómo usar rpm-ostree status y rpm-ostree cleanup para que las capas del sistema no se dupliquen en cada arranque."
---
## Por qué se acumulan las capas

Cada vez que instalas o quitas algo con rpm-ostree se genera un nuevo deployment, y si no limpias vas acumulando entradas en el menú de arranque. Para ver cómo está el sistema:

```bash
rpm-ostree status
```

Y para limpiar los deployments que ya no hacen falta:

```bash
rpm-ostree cleanup -r
```

Ojo con el orden: es `rpm-ostree cleanup -r`, no `rpm-ostree -r cleanup`. La opción `-r` elimina el deployment de rollback; si lo que quieres es quitar los deployments pendientes, la opción es `-p`.

**Nota:** la idea es que las modificaciones a la imagen del sistema no aparezcan repetidas o duplicadas en cada arranque. Para comprobar que el proceso salió bien, vuelve a ejecutar `rpm-ostree status` y deberías ver una sola rama con capas (layered) y la local.
