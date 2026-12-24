---
title: "Identificar el app_id o class de una ventana en Sway y Hyprland"
date: 2022-01-07T01:36:09-06:00
draft: false
tags: ["sway", "hyprland", "wayland", "linux"]
categories: ["guias"]
summary: "Comandos para consultar qué identificador reporta cada ventana y poder escribir reglas por aplicación en Wayland."
---
## Saber cómo se llama cada ventana

Cuando quieres escribir reglas por aplicación (ventanas flotantes, asignar workspaces, opacidad, etc.) necesitas saber qué identificador reporta cada ventana. En Wayland es el equivalente al `wmclass` de Xorg.

### Sway

```bash
swaymsg -t get_tree | grep 'app_id\|class' | uniq
```

### Hyprland

```bash
hyprctl clients | grep 'app_id\|class' | uniq
```

Si la salida te queda muy sucia, puedes filtrar solo los `app_id` únicos con jq:

```bash
swaymsg -t get_tree | jq -r '.. | objects | select(.app_id) | .app_id' | sort -u
```

Con ese nombre ya puedes escribir tus reglas sin adivinar.
