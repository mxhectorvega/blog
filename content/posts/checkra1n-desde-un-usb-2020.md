---
title: "Checkra1n desde un USB: RA1NUSB y el minimo de 1 GB (2020)"
date: 2020-01-20T19:07:16-08:00
draft: false
aliases:
  - /posts/tutorial-ra1nusb-jailbreak-ios-video-2020/
  - /posts/checkra1n-linux-usb-minimo-video-2020/
tags: ["ios", "jailbreak", "checkra1n", "ra1nusb", "linux", "usb", "video"]
categories: ["video"]
summary: "Los dos videos de 2020 en los que lleve Checkra1n a un USB arrancable: primero el metodo RA1NUSB (12:26, 20 de enero) y despues el mas simple, un USB minimo de 1 GB (7:03, 9 de febrero)."
---

Este post cubre **los dos videos de 2020** en los que el mismo problema se resolvió igual: meter la herramienta en una **memoria USB arrancable** y trabajar desde ahí. Primero el metodo **RA1NUSB** (12:26, 20 de enero de 2020) y unas semanas despues la version minima, con un **USB de 1 GB** (7:03, 9 de febrero de 2020).

Y tiene sentido contarlos juntos: son la misma idea afinada dos veces. Si el problema era necesitar un sistema compatible para correr `checkra1n`, la solución fue **arrancar ese sistema desde un USB** en lugar de instalarlo.

## Que resuelve

La pregunta que sigue a cualquier herramienta que "no corre en mi sistema": por que instalar algo, si puedo **arrancar otra cosa** y trabajar desde ahi.

```text
no tengo Mac            -> ok
no quiero particionar   -> ok
no quiero perder Windows -> ok, el disco no se toca
```

Lo que se saca del disco, se arranca del USB: la computadora queda intacta porque nunca se instalo nada en ella.

## Video 1: RA1NUSB, el metodo todo en uno (20 de enero de 2020, 12:26)

El primer intento de esta idea, y el mas "armado": una imagen preparada con el entorno y la herramienta listos.

- **El armado del USB** con la imagen preparada, desde Windows.
- **El arranque desde el USB** y los ajustes de arranque necesarios para que la memoria tome el control.
- **La ejecución de la herramienta** ya arriba, y el orden de conexión del dispositivo.
- **Los tropiezos tipicos:** el iPhone que no se detecta, el puerto USB, y el arranque que se va al disco en lugar del USB.

## Video 2: el USB minimo de 1 GB (9 de febrero de 2020, 7:03)

La segunda vuelta es la mas limpia de la serie: sin subsistema, sin particiones, sin Mac. La apuesta es la minima —**una memoria USB de 1 GB y nada mas**— y el entorno es **Checkn1x**, una imagen que arranca lo justo para hacer una cosa.

- **Los requisitos, literalmente:**
  ```text
  memoria USB de 1 GB como minimo
  la imagen del entorno (Checkn1x)
  el grabador de imagenes para prepararla desde Windows
  ```
- **La preparacion del USB** con el grabador de imagenes.
- **El arranque** desde el USB y el ajuste del orden de arranque.
- **La ejecución:** entrar como `root` y llamar a la herramienta —con el detalle de pedirle que arranque el entorno grafico, que es el paso que se olvida—.
- **Los tropiezos:** cuando el dispositivo no aparece, el remedio documentado es probar otro puerto USB hasta que lo detecte.

## Notas de la época

- **La ventaja real era la reversibilidad.** Un USB no toca el disco: si algo falla, sacas la memoria y arrancas Windows como si nada.
- **El detalle del metodo:** no es "instalar en un USB", es **arrancar el sistema desde el USB**. Esa diferencia explica por que no se pierde nada.
- **El requisito del arranque:** cambiar el orden de arranque en la BIOS/UEFI y, en muchos equipos, desactivar el arranque seguro para que el sistema de la memoria tome el control.
- **El USB de 1 GB dice todo del diseño:** no es un Linux completo, es una imagen desechable que hace una sola cosa.
- **La alternativa que use alguna vez:** una distro en vivo y ejecutar la herramienta directo. El USB es la version portatil de la misma idea, sin depender de otra PC.

## Lo que diria hoy

- **Es material de 2020 y de iOS 13.x.** Las versiones compatibles y las herramientas cambiaron por completo; esto se lee como documentacion historica de un momento muy concreto, no como receta.
- **Lo que se sostiene es la idea:** un medio arrancable minimo sigue siendo la forma mas limpia y mas honesta de probar algo sin comprometer el equipo. Es la misma razon por la que hoy un USB de diagnostico sigue siendo lo primero que se carga.

## Ver tambien

- [Checkra1n en Windows: preparar la PC con el subsistema Ubuntu](/posts/checkra1n-windows-subsistema-ubuntu-video-2020/) — la version anterior, antes del USB: subsistema en lugar de memoria arrancable.
- [iCloud bypass en iOS 13.3.x desde Windows](/posts/tutorial-icloud-bypass-ios-133-windows-video-2020/) — para que se usaba esto en la serie.
- [Checkra1n 0.10.1 para iOS 13.4 y 13.4.5 desde USB](/posts/checkra1n-0101-ios-134-linux-usb-video-2020/) — la continuacion, cuando cambio la version de iOS.
