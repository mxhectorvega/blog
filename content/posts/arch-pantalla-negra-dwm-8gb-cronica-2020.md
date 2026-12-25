---
title: "Arch, la pantalla negra y los 8 GB: cuando dwm me dejo editar video"
date: 2020-07-20T22:00:00-06:00
draft: false
tags: ["historia", "arch", "dwm", "suckless", "linux", "cronica"]
categories: ["homelab"]
summary: "Segunda cronica: migrar a Arch a lo bruto (sin entorno grafico), entender los gestores de ventanas de mosaico y descubrir que con dwm podia editar video en una maquina de 8 GB. Fecha aproximada."
---

Esta es la etapa de la que más aprendí y la que peor se ve contada desde afuera, porque suena a sufrimiento gratuito: **instalé Arch sin entorno gráfico**. Una pantalla negra, una terminal, y una idea fija: sacarle jugo a los **8 GB de RAM** que tenía.

## Por qué a lo bruto

Porque quería entender. Manjaro me había tapado con capas cómodas —instalador gráfico, gestor de paquetes con botones, utilidades propias— y toda esa comodidad tiene un costo en RAM y en ignorancia. Arch no te esconde nada: te entrega el sistema y te dice "ahí está el kernel, arréglate".

Y cuando no hay entorno gráfico pasan dos cosas:

```text
1  aprendes que un sistema es: kernel + servicios + shell
   (el escritorio bonito es una capa encima, no el sistema)
2  cualquier cosa que instales la eliges TU, con su costo
```

## El hallazgo: los gestores de ventanas de mosaico

Buscando cómo tener algo gráfico sin cargar un escritorio completo, llegué a los **window managers de mosaico**: en lugar de ventanas flotantes que acomodas con el ratón, el gestor **las organiza solo**, en mosaico, y tú te mueves por ellas con atajos.

Me quedé con **dwm**, de la familia *suckless*. Y aquí viene la parte que me sorprendió: la sorpresa no fue que la máquina fuera más rápida, fue **para qué alcanzaba**.

```text
antes  un escritorio completo se comia la RAM
       -> editar video: ni pensarlo
despues dwm + herramientas minimas
       -> PODIA EDITAR VIDEO EN POST-PRODUCCION
```
Yo ya había subido uno o dos videos al canal, así que esa noticia me cayó como un regalo: la máquina humilde que tenía alcanzaba para producir, no solo para consumir.

## Lo que aprendí a la mala

- **dwm no se configura: se compila.** Su configuración es código C. Si quieres cambiar un atajo, editas y recompilas. Al principio me pareció una tortura; después entendí que eso es exactamente lo que quería: nada entre el sistema y yo.
- **mi configuración se rompía porque no entendía el orden.** Un cambio en la barra y otra cosa dejaba de arrancar. Con el tiempo armé una configuración concreta, ordenada, que ya aguanta que la toque.
- **los parches de la comunidad son documentación viva.** Ahí aprendí más leyendo el código de otros que en cualquier manual.

## Lo que salió de aquí

Dos consecuencias que son el resto de esta crónica: me metí de lleno en los **window managers** (y de ahí a personalizarlos, leer código ajeno, editarlo para ver qué cambiaba) y me quedó la costumbre de **medir antes de adornar**. Ninguna de las dos me dejó tranquilo, y eso es el siguiente capítulo.

## Ver también

- [Capitulo anterior: Manjaro KDE, el gancho](/posts/manjaro-kde-el-gancho-cronica-2020/)
- [Capitulo siguiente: window managers, BlackArch y el distrohopping](/posts/window-managers-blackarch-distrohopping-cronica-2021/)
- [Instalar bspwm compilando en Arch](/posts/instalar-bspwm-arch-compilando-video-2020/) — el video de esa época.
