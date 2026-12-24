---
title: "Comandos básicos de tmux"
date: 2021-06-07T21:53:57-06:00
draft: false
tags: ["tmux", "terminal", "linux", "atajos"]
categories: ["guias"]
summary: "Guía de atajos esenciales de tmux para quien parte de cero: sesiones, ventanas y paneles."
---
En tmux los atajos por defecto pueden resultar confusos si nunca lo has usado, así que esta guía es para quien parte de cero.

**Nota:** cuando hablemos del **prefijo** nos referimos a `Ctrl + b`, el prefijo por defecto de tmux.

## Gestión de ventanas (modo novato)

`(prefijo) + (Shift + ?)` te muestra un menú con las acciones disponibles y qué tecla pulsar para cada una.

## Gestión de ventanas (modo pro)

`(prefijo)` + ...

## Comandos de sesión

- `(Shift + S)`: lista de sesiones.
- `($)`: renombra la sesión actual.
- `(Shift + D)`: separa la sesión actual.
- `(?)`: muestra la página de ayuda de tmux.

## Comandos de ventana

- `(Shift + C)`: crea una ventana nueva.
- `(,)`: renombra la ventana actual.
- `(Shift + W)`: lista las ventanas.
- `(Shift + N)`: pasa a la siguiente ventana.
- `(Shift + P)`: va a la ventana anterior.
- `(0 a 9)`: salta al número de ventana indicado.

## Comandos de panel

- `(%)`: crea una división horizontal.
- `(")`: crea una división vertical.
- `(Shift + H)` o flecha izquierda: muévete al panel de la izquierda.
- `(Shift + I)` o flecha derecha: muévete al panel de la derecha.
- `(Shift + J)` o flecha abajo: muévete al panel de abajo.
- `(Shift + K)` o flecha arriba: muévete al panel de arriba.
- `(Shift + Q)`: muestra brevemente los números de los paneles.
- `(Shift + O)`: recorre los paneles en orden; cada pulsación te lleva al siguiente.
- `(})`: intercambia la posición del panel actual con el siguiente.
- `({)`: intercambia la posición del panel actual con el anterior.
- `(Shift + X)`: cierra el panel actual.

*Actualizado (2026): el prefijo por defecto de tmux es `Ctrl + b`, no `Ctrl + Shift + b`. Si tu configuración usa otro, ajústalo en tu `~/.tmux.conf`.*
