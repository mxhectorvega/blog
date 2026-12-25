---
title: "Descargas sin estar enfrente: JDownloader, su API y los solvers de captcha"
date: 2026-12-25T00:56:00-06:00
draft: false
tags: ["jdownloader", "descargas", "captcha", "cloudflare", "api", "homelab"]
categories: ["homelab"]
summary: "El problema no era bajar archivos: era que el gate del captcha exige un navegador y yo queria mandar el link desde el telefono y olvidarme. Esta es la trastienda: la cola, la API y dos solvers corriendo como servicio."
---

Este servicio no tiene que ver con ver películas: tiene que ver con **no estar enfrente de la computadora** cuando algo se descarga. Y con la parte de atrás del streaming casero que nadie cuenta: las páginas de enlaces no te dan un archivo, te dan un **gate** —una nube que verifica el navegador, un contador que hay que esperar, un captcha— y sin resolver ese gate, la descarga no empieza.

## El problema, con nombre

```text
1  bajar un archivo desde una pagina de enlaces
   -> el link no es directo: hay verificacion de navegador
   -> a veces un captcha interactivo
2  hacerlo desde donde estes, no desde el escritorio
3  y que el archivo acabe en la biblioteca del media,
   no en un escritorio cualquiera olvidado
```

El punto 1 es una trampa de diseño: los *solucionadores* de captcha clásicos trabajan sin navegador, y los gates modernos exigen un navegador **de verdad** (renderizar JavaScript, ejecutar el desafío, devolver la cookie). Eso cambió la forma de la solución.

## El desarrollo: la cola, la API y dos solvers

Tres piezas, cada una con su trabajo:

```text
JDownloader 2   la cola: paquetes, reconexion, limites,
                y un servidor web propio para verla desde fuera
API MyJD        mandar links por script, sin tocar la interfaz
solvers         dos servicios que resuelven el gate del
                navegador y entregan la respuesta
```

Sobre los solvers: en vez de resolver el captcha a mano cada vez, quedan **corriendo como servicio** y listos. Uno emula el navegador y devuelve la cookie de verificación (el reemplazo moderno del solucionador clásico); el otro habla con APIs de páginas que verifican el cliente. Con los dos arriba, la próxima vez que un enlace te frene con un desafío, no hay que improvisar: se resuelve y sigue.

La pieza que hace todo cómodo es la **API**: manda un link desde un script y el trabajo ocurre solo. Se puede disparar desde el teléfono, desde un bot, desde donde sea. Es la diferencia entre "tengo un descargador" y "tengo una cola que trabaja aunque yo no esté".

## Pre-producción: destino y trastienda

- **El destino se decide antes.** La carpeta de descargas **no es el escritorio**: es una carpeta que el servidor de medios ya vigila, así que lo que baja aparece en el catálogo solo. Esto es lo que vuelve útil todo el montaje.
- **Las credenciales, en su archivo.** La cuenta del gestor y el secreto de la API viven en un archivo con permisos cerrados, nunca en la línea de comandos (donde quedan en el historial) ni en el chat.
- **Los solvers, con reinicio automático.** Si el servicio de verificación se cae y no vuelve solo, todo lo que dependa de él se arrastra. Se los deja con política de reinicio.
- **Separar "bajar" de "publicar".** El que descarga y el que sirve son servicios distintos; el archivo los cruza por el sistema de archivos, no por configuración compartida.

## Post-producción: cómo se comprueba

- **Cada solver responde.** No basta con que el contenedor esté "arriba": se le pregunta y contesta (uno devuelve su estado por HTTP; el otro, su mensaje de que está listo para recibir una URL).
- **El paquete avanza en la cola.** Un link enviado por API aparece como paquete en el gestor; si no aparece, el problema es la API o la autenticación, no el enlace.
- **El archivo aterriza en la biblioteca.** Que el servidor de medios lo detecte es la prueba de que el destino está bien configurado.
- **El caso real, documentado:** volver a bajar títulos pesados en una versión más razonable (1080 en vez de un bitrate de cine) requirió exactamente estas tres piezas: **navegador que resuelva el gate, solucionador de captcha y el gestor de descargas**. Se hizo, y con esto la colección dejó de estrangular el disco.

## Adaptación a la vida diaria

- **Se manda el link y se olvida.** Desde el teléfono, desde la computadora de la casa, desde dondeca. La cola trabaja sola.
- **Se ve la cola desde fuera.** El gestor tiene su interfaz web publicada, así que se puede revisar desde el teléfono.
- **Lo que baja ya está listo para verse.** Sin copiar de un lado a otro: llega al catálogo.
- **Los gates dejaron de ser un bloqueo.** Cuando un enlace frena, hay un servicio esperando para resolverlo, no un humano.

## Lo que aprendí

- **Los gates modernos exigen navegador.** Un solucionador sin navegador no resuelve un desafío que necesita JavaScript. Entender eso ahorra días de pelear con la herramienta equivocada.
- **Si un gate existe, va como servicio.** Correr el solucionador *a demanda* es improvisar; tenerlo levantado es infraestructura.
- **La API es lo que lo vuelve útil.** Un gestor de descargas sin API es una interfaz que hay que mirar; con API es una cola que trabaja cuando no estás.
- **Separar entrada y salida.** El destino de descarga es una carpeta vigilada por el servicio de medios: eso es lo que convierte "archivos" en "biblioteca".
- **Un secreto en el chat ya está comprometido.** Credenciales en archivos con permisos cerrados, y si se filtró algo, se rota.
- **Si el que resuelve no vuelve solo, todo se cae con él.** Política de reinicio, como cualquier otro servicio del que dependes.

## Fuentes

- JDownloader 2, documentación de su API de control remoto y de la imagen de contenedor usada.
- Los solucionadores de verificación de navegador: sus repositorios y su API (formato compatible con el del solucionador clásico).
- Notas internas del homelab: despliegue del gestor, de los solvers y verificación de la cola.
