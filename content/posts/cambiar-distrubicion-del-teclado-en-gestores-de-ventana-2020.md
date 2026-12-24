---
title: "Cambiar la distribución del teclado en Xorg desde la terminal"
date: 2020-10-05T00:06:16-06:00
draft: false
tags: ["linux", "arch", "xorg", "teclado", "guia"]
categories: ["guias"]
summary: "setxkbmap para pruebas rápidas y localectl para dejar el layout en español o latinoamericano de forma permanente."
---
## Cambio rápido y temporal

Si solo quieres probar cómo se siente el teclado en español sin tocar la configuración del sistema:

```bash
setxkbmap -layout es
```

Y para latinoamericano:

```bash
setxkbmap -layout latam
```

Esto se pierde al cerrar la sesión de Xorg, así que sirve más para salir del apuro que para quedarse.

## Dejarlo permanente

Para que el cambio sobreviva reinicios uso `localectl`, que escribe la configuración en `/etc/X11/xorg.conf.d/`:

```bash
localectl set-x11-keymap latam
```

O, si prefieres español de España:

```bash
localectl set-x11-keymap es
```

Cierras sesión y vuelves a entrar para verlo aplicado. Si andas en Wayland, `localectl` también funciona, aunque cada compositor puede tener su propia capa de configuración encima.
