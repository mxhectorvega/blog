---
title: "FileBrowser: mis archivos fuera de casa, sin limite de tamano ni de velocidad"
date: 2026-12-25T01:01:00-06:00
draft: false
tags: ["filebrowser", "archivos", "compartir", "almacenamiento", "homelab"]
categories: ["homelab"]
summary: "Mandar un archivo grande por mensajeria es pelear con el limite de tamano; usar la nube de alguien es pelear con la cuota y la velocidad. FileBrowser resuelve las dos: mis archivos, mi ancho de banda, con mis permisos."
---

Hay una necesidad que no se resuelve sola: **un archivo grande que tiene que llegar a alguien**. Y las dos vías obvias tienen su precio. La mensajería pone un tope de tamaño y te obliga a trocear o a rendirte. La nube de un tercero sube el archivo a su infraestructura, con cuota, con velocidad que no decides y —si es un documento serio— con tu contenido en manos de alguien más. En un homelab eso se puede resolver de otra manera.

## El problema, con nombre

```text
1  mandar/recibir archivos grandes sin "el archivo pesa demasiado"
2  llegar a mis archivos cuando no estoy en casa
3  compartir con alguien de afuera sin darle acceso a todo
4  y que la velocidad sea la de mi linea, no la del plan gratuito
   de otro
```

El punto 3 es el que más se descuida: compartir no es dar acceso. Durante mucho tiempo la alternativa fue "sube a tal web y comparte el link", que es exactamente lo que quieres evitar cuando el archivo tiene datos de verdad.

## El desarrollo: un servidor de archivos propio, con cuentas

FileBrowser es un administrador de archivos web: se apunta a una carpeta del servidor y se expone como un explorador con usuarios, permisos y enlaces para compartir. Lo monté sobre el almacenamiento que ya tengo, publicado por el mismo túnel que el resto del homelab, y con autenticación delante.

```text
almacenamiento  mi disco (no una copia en la nube ajena)
capa            servidor de archivos con usuarios y permisos
publicacion     por el tunel, con autenticacion
compartir       enlaces con caducidad para quien lo necesite
```

La decisión importante es de dónde **no** cuelga: no cuelga de un servicio de mensajería ni de una cuenta de terceros. Cuelga de mi disco y sale por mi línea. Ese es todo el cambio: **el archivo va de mi casa a la otra persona**, con mi ancho de banda, y no pasa por la infraestructura de nadie más.

La variante que uso (la reescritura moderna, *quantum*) trae búsqueda y un manejo más fino de fuentes, que es lo que convierte un explorador de carpetas en una herramienta: encontrar el archivo, no navegarlo.

## Pre-producción: permisos, alcance y respaldo

- **Una cuenta por persona, no una cuenta compartida.** Si el enlace es de una persona, tiene su usuario; el acceso se revoca sin cambiar la contraseña de todos.
- **Alcance mínimo.** No se expone la raíz del almacenamiento: se expone la carpeta que tiene sentido. Lo que no se publica, no se filtra.
- **Autenticación delante, siempre.** El túnel es cómodo, pero una carpeta de archivos sin login es un buzón abierto. Aquí hay login de la aplicación y además el acceso de la capa que publica.
- **Respaldos aparte.** El servidor de archivos no es el respaldo: los datos viven en el almacenamiento, y ese almacenamiento se respalda por su cuenta.
- **Nada de contraseñas en archivos versionados.** Las cuentas de la aplicación viven en su base, y los secretos de despliegue en archivos con permisos cerrados.

## Post-producción: cómo se comprueba

- **Que responda y que autentique.** Primero que el servicio conteste; después, que sin credenciales no entregue nada. Las dos cosas se prueban por separado.
- **Que suba y baje con integridad.** Un archivo grande se sube, se baja y se compara —tamaño y suma de verificación— porque una transferencia "completa" puede haber llegado truncada.
- **Que el enlace de compartir caduque.** Se prueba que el enlace viejo deja de servir; un enlace eterno es un acceso eterno.
- **Que el respaldo del almacenamiento esté al día.** El servicio puede estar perfecto y el dato en riesgo: son dos verificaciones distintas.

## Adaptación a la vida diaria

- **Un archivo grande llega sin ceremonia.** Se comparte el enlace y el otro lo baja; sin límite de tamaño y a la velocidad de la línea.
- **La casa entra desde cualquier aparato.** El teléfono, la tablet, la computadora de fuera: la misma carpeta, con su cuenta.
- **Compartir sin abrir la casa.** Quien recibe un enlace ve lo del enlace, no el resto del almacenamiento.
- **Si estoy fuera, igual llego.** Es el servicio que me deja trabajar con mis archivos cuando no estoy en la red de casa.

## Lo que aprendí

- **El límite de tamaño de la mensajería no es una ley de la física.** Es el diseño de esa herramienta; con tu propio servidor, el límite lo pones tú.
- **Compartir y dar acceso no son lo mismo.** Enlaces con caducidad para lo temporal; cuentas con permisos para lo permanente.
- **Expón la carpeta, no la raíz.** El alcance mínimo evita el accidente de subir lo que no debías.
- **El servidor de archivos no es el respaldo.** Uno publica, el otro guarda; se respaldan y se verifican por separado.
- **La velocidad la decides tú.** Con tu línea, la transferencia es la que tienes, no la del plan gratuito de otro.
- **Toda carpeta publicada necesita login.** Comodidad sin autenticación es un buzón abierto.

## Fuentes

- FileBrowser (y su variante *quantum*), documentación oficial: usuarios, permisos, fuentes y enlaces de compartir.
- Notas internas del homelab: despliegue sobre el almacenamiento, publicación detrás de autenticación y verificación de transferencias.
