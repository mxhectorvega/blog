---
title: "Restaurar configuraciones (configs) generales de gnome42 control center"
date: 2022-05-04T23:27:25-06:00
draft: true
tags: ["arch", "gnome"]
categories: ["guias"]
summary: "RESTAURAR CONFIGURACIONES (CONFIGS) GENERALES DE GNOME42 CONTROL CENTER gsettings reset org.gnome.Settings…"
---
```
gsettings reset org.gnome.Settings last-panel
```

O en el mejor de los casos ejecute

```
dconf reset -f /org/gnome/
```
