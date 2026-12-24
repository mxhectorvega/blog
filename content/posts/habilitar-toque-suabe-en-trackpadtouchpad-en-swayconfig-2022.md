---
title: "Activar el toque suave y el scroll natural en el trackpad de Sway"
date: 2022-01-07T01:37:29-06:00
draft: false
tags: ["sway", "wayland", "touchpad", "linux"]
categories: ["guias"]
summary: "Dos líneas en la configuración de Sway para que el touchpad responda al tap y haga scroll natural."
---
## Toque suave en el trackpad

Por defecto el touchpad de Sway no responde a un toque simple: hay que presionar físicamente. Para activar el *tap to click* y el desplazamiento natural, agrega esto a tu `~/.config/sway/config`:

```bash
input type:touchpad {
    tap enabled
    natural_scroll enabled
}
```

Recarga la configuración con:

```bash
swaymsg reload
```

Y listo. Si el scroll natural no te gusta, cambia `enabled` por `disabled` en esa línea y vuelve a recargar.
