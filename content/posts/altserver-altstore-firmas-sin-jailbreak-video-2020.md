---
title: "AltServer y AltStore: instalar apps fuera de la tienda (sin jailbreak)"
date: 2020-04-03T15:57:43-07:00
draft: false
tags: ["ios", "altstore", "altserver", "apps", "video"]
categories: ["video"]
summary: "Instalar aplicaciones de terceros en el iPhone sin jailbreak y sin pasar por la tienda oficial, con AltServer desde la computadora. Acompana al video del mismo nombre (8:24)."
---

Este post acompana al video **COMO USAR E INSTALAR ALTSERVER / ALTSTORE TUTORIAL** (8:24, publicado el 3 de abril de 2020). Después de varias semanas de jailbreak y bypass, este video va por otro camino: conseguir apps fuera de la tienda **sin** modificar el sistema.

## Qué resuelve

```text
el usuario quiere una app que no esta en la tienda
no quiere (o no puede) hacer jailbreak
y tampoco quiere depender de las tiendas de apps alternativas
  en linea, que son un deposito de perfiles raros y anuncios
```

La propuesta de AltStore es la más elegante de la época: usar la computadora como **servidor de firmas**. La PC corre un pequeño servicio, el teléfono instala una app que le habla por la red local, y esa app firma e instala paquetes de aplicaciones con tu propia cuenta. Es el mismo mecanismo que usa el sistema para desarrollo, aprovechado para uso propio.

## Lo que cubre el video

- **La instalación del servidor (AltServer) en la computadora** y su requisito de fondo: el servicio de iCloud para Windows, que es lo que le da la capacidad de firmar.
- **La instalación de la app en el teléfono** desde esa computadora, con el mismo cable o por la red local.
- **Cómo se instalan paquetes de aplicaciones de terceros (`.ipa`)** desde la app.
- **El "por qué se vence"**: los perfiles de este tipo tienen que re-firmarse cada cierto tiempo, y eso explica el ritual de volver a conectar el teléfono.

## Notas y requisitos

- **El requisito que más se atora:** el servicio de iCloud para Windows instalado y con sesión. Sin eso, el servidor no firma y la app no se instala.
- **Se firma con tu cuenta**, no con un certificado raro: por eso el perfil aparece en los ajustes del sistema y caduca.
- **La diferencia con el jailbreak es la clave del video:** aquí no se modifica el sistema. Se usa una capacidad que el sistema ya tiene (aceptar apps firmadas por tu cuenta) de una forma para la que no fue pensada.

## Lo que diría hoy

- **El mecanismo sigue existiendo y sigue siendo útil**: la idea de una computadora que firma apps para tu teléfono sobrevive, con herramientas más maduras.
- **El re-firmado sigue siendo el precio.** Cualquier cosa instalada por esta vía necesita mantenimiento periódico; si eso te molesta, este no es el camino.
- **Y el límite sigue siendo el mismo:** son apps firmadas por tu cuenta, no un sistema abierto. La diferencia con el jailbreak es exactamente esa.

## Ver también

- [Checkra1n desde un USB (RA1NUSB y el minimo de 1 GB)](/posts/checkra1n-desde-un-usb-2020/) — el otro camino: arrancar el sistema desde una memoria.
- [Exprimiar una PC vieja para jugar: la guía de 2020](/posts/optimizacion-pc-antiguo-gaming-video-2020/) — el video del mismo día, del lado de Windows.
