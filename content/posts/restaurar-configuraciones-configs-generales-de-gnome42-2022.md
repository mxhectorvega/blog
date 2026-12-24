---
title: "Restaurar la configuración general de GNOME"
date: 2022-05-04T23:27:25-06:00
draft: false
tags: ["gnome", "gsettings", "dconf", "configuración"]
categories: ["guias"]
summary: "Dos comandos para devolver a su estado por defecto un panel del centro de control de GNOME o toda la configuración del escritorio."
---
Si el centro de control de GNOME se queda abierto en un panel raro o con un estado que no te gusta, puedes devolver ese ajuste a su valor por defecto:

```bash
gsettings reset org.gnome.Settings last-panel
```

Y si lo que quieres es empezar de cero con toda la configuración de GNOME:

```bash
dconf reset -f /org/gnome/
```

Ojo con el segundo: borra todos los ajustes de GNOME, así que úsalo solo cuando de verdad quieras dejarlo limpio.

*Actualizado (2026): el texto original hablaba de GNOME 42; hoy GNOME va por versiones mucho más recientes, pero `gsettings` y `dconf` siguen funcionando igual.*
