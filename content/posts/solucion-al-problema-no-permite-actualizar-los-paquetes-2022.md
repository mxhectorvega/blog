---
title: "Cómo arreglé que GNOME Software y la terminal no actualizaran paquetes"
date: 2022-08-15T20:59:52-06:00
draft: false
tags: ["fedora silverblue", "rpm-ostree", "grub", "gnome software", "actualizaciones"]
categories: ["guias"]
summary: "GNOME Software y el terminal se negaban a actualizar paquetes en mi Silverblue; el culpable era un grub2-mkconfig que nunca terminó de ejecutarse."
---
## El síntoma

GNOME Software no me dejaba actualizar paquetes y en la terminal pasaba exactamente lo mismo. Busqué soluciones publicadas, pero no las apliqué: no sabía si me servirían en mi caso, así que preferí investigar por mi cuenta.

## Lo que encontré

Revisando el estado del sistema con:

```bash
rpm-ostree status
```

vi que en una actualización anterior no se había terminado de ejecutar `grub2-mkconfig`. Ahí estaba el origen del problema.

## La solución

Limpiar la caché, refrescar los metadatos, regenerar la configuración de GRUB y reiniciar:

```bash
rpm-ostree cleanup -m && rpm-ostree refresh-md && sudo grub2-mkconfig && systemctl reboot
```

Después del reinicio ya pude actualizar sin problema, tanto desde GNOME Software como desde la terminal.

*Actualizado (2026): conservo el comando tal cual lo publiqué. Ojo con `grub2-mkconfig`: normalmente necesita `-o /boot/grub2/grub.cfg` para escribir la configuración; sin ese flag solo imprime el resultado en pantalla.*

![Cómo arreglé que GNOME Software y la terminal no actualizaran paquetes](/images/telegram/photo_177@15-08-2022_20-59-52.jpg)
