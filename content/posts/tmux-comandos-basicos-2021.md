---
title: "Tmux comandos básicos"
date: 2021-06-07T21:53:57-06:00
draft: true
tags: ["terminal"]
categories: ["guias"]
summary: "TMUX COMANDOS BÁSICOS En tmux los comandos por defecto los que no estan acostumbrados suelen ser medio complicado y…"
---
* En tmux los comandos por defecto los que no estan acostumbrados suelen ser medio complicado y difícil de entender asi que está guía está direccionada a las personas que sabes cero de tmux.

**NOTAS**

*Cada vez que hablemos de `( prefijo )` en la guia nos referimos a este comando `( ctrl + shift + b )`

* Gestion de ventanas (MODO NUB):

- `( prefijo ) + ( SHIFT +  <> )`

te aparecerá un pequeño menu
donde te dirá que apretar para ejecutar diferentes acciones.
 
-----------------------------------------

* Gestion de ventanas (MODO PRO HACKER)

- `(prefijo)`  + ........

* Comandos de sesión

`( SHIFT + S )` : Lista de sesiones.

`( $ )` : Cambiar el nombre de la sesión actual.

`( SHIFT + D )` : Separar sesión actual.

`( ? )` : Muestra la página de ayuda en tmux.

* Comandos de ventana

`( SHIFT + C )` : Crear una nueva ventana.

`( , )` : Cambia el nombre de la ventana actual.

`( SHIFT + W )` : Lista las ventanas.

`( SHIFT + N )` : pasar a la siguiente ventana.

`( SHIFT + P )` : Ir a la ventana anterior.

`( 0 a 9 )` : mover al número de ventana especificado.
Comandos del panel

`( % )` : Crea una división horizontal.

`( “ )` : Crea una división vertical.

`( SHIFT + H ) o ( flecha izquierda )` : muévete al panel de la izquierda.

`( SHIFT + I ) o ( flecha derecha )` : muévete al panel de la derecha.

`( SHIFT + J ) o ( flecha hacia abajo )` : muévete al panel de abajo.

`( SHIFT + K ) o ( flecha arriba )` : muévete al panel de arriba.

`( SHIFT + Q )` : Muestra brevemente los números de los paneles.

`( SHIFT + O )` : puedes moverte por los paneles en orden. Cada pulsación te lleva a la siguiente, hasta que recorras todas ellas.

`( } )` : Intercambia la posición del panel actual con el siguiente.

`( { )` : Intercambia la posición del panel actual con el anterior.

`( SHIFT + X )` : cierra el panel actual.
