---
title: "Arcane: orquestar contenedores sin teclear comandos"
date: 2026-12-25T01:00:00-06:00
draft: false
tags: ["arcane", "docker", "contenedores", "panel", "homelab"]
categories: ["homelab"]
summary: "Veinte contenedores y una pregunta repetida: cual se cayo y por que. Arcane es la capa grafica que responde eso sin abrir la terminal, sin dejar de tener el compose versionado debajo."
---

Un homelab con contenedores tiene un problema operativo que no aparece en los tutoriales: **mirar**. No configurar, no instalar: mirar. ¿Qué está arriba? ¿Qué se cayó a las 3 de la mañana? ¿Ese reinicio lo causó mi cambio o el contenedor ya venía fallando? Se puede responder tecleando comandos, y de hecho lo hago. Pero hay una diferencia entre poder y querer, y en la operación diaria la terminal no siempre es el mejor instrumento.

## El problema, con nombre

```text
20+ contenedores repartidos en un host
  -> que esta arriba y que no, de un vistazo
  -> ver el log del que falla, sin adivinar el id
  -> reiniciar uno sin tirar los demas
  -> y saber de donde salio su stack: que compose lo define
```

Y un requisito de diseño que para mí no es negociable: **la fuente de verdad sigue siendo el archivo de composición**. Una interfaz que administra contenedores sin que se pueda leer su definición versionada es una caja negra que la próxima vez que se rompa no vas a poder reproducir.

## El desarrollo: Arcane sobre Docker

Arcane es un panel para administrar y orquestar contenedores: estado, logs, arranque y parada, variables y proyectos, todo desde el navegador. Lo puse como capa **encima** del motor de contenedores, no en lugar de él, y eso es lo que hace que sea seguro:

```text
de base    el motor de contenedores y sus archivos de composicion
encima     el panel: estado, logs, acciones, ordenar sin teclear
en Git     las definiciones; el panel las lee, no las inventa
```

Su **API** está documentada con esquemas (cada respuesta declara su forma), así que además de usar el panel, se puede consultar por script: estado del sistema, versión, y lo que haga falta automatizar. Eso importa cuando quieres que un cron revise que todo siga arriba en vez de que un humano abra la interfaz.

Y una regla que aprendí en carne propia: **no conviven en la misma máquina el panel y el agente**. Se pisan. Va uno por host, y el que administra no vive donde se administra.

## Pre-producción: dónde y con qué respaldo

- **Dónde vive.** El panel corre en un contenedor aparte, con su almacenamiento propio, y no comparte ciclo de vida con lo que administra.
- **Los archivos de composición, en uno o dos lugares claros.** Proyecto por servicio, con su carpeta y su nombre. Cuando el panel muestra "proyecto X", debe existir un archivo que lo defina.
- **Credenciales y llaves fuera del repositorio.** El panel pide acceso al motor: eso es una llave maestra, y va con permisos cerrados, no en el texto de un compose público.
- **Un respaldo antes de tocar.** Como cualquier pieza que administra: si el panel se rompe, la operación no se detiene, pero conviene saber cómo volver.

## Post-producción: cómo se comprueba

- **Que el estado sea el real.** El panel dice arriba/abajo; la comprobación es contra el motor, no contra el panel.
- **Que la versión sea la que crees.** El propio panel declara su versión y **avisa si hay una nueva**. La mía venía atrás: **v2.17.3 en uso, con v3.5.0 disponible**. Saberlo es la diferencia entre "está actualizado" y "está funcionando"; un panel desactualizado es deuda técnica silenciosa y encima es la puerta de administración de todo el host.
- **Que las definiciones sean las que sirven.** Si el panel muestra un servicio, su compose debe estar en la carpeta de proyectos, no en la cabeza de quien lo montó.

## Adaptación a la vida diaria

- **Abrir y ver.** El estado de los contenedores deja de ser una pregunta que exige terminal.
- **Reiniciar es un botón.** Con el log al lado, para decidir si el reinicio arregla algo o solo reinicia el mismo problema.
- **Ver el log sin adivinar identificadores.** Lo que antes era copiar y pegar salidas largas, ahora es leer.
- **Administrar desde cualquier pantalla de la casa**, no solo desde la computadora donde tengo la llave.

## Lo que aprendí

- **La interfaz gráfica no reemplaza al archivo versionado.** El panel es para operar; el compose es para reproducir. Si solo tienes el panel, tienes una máquina de estados que no puedes reconstruir.
- **Panel y agente en la misma máquina se pelean.** Reparte roles: uno administra, otro hace el trabajo.
- **Un panel desactualizado es un riesgo, no una estética.** Es la puerta a todo el host; revisa su versión como revisas la del sistema.
- **La API del panel vale tanto como el panel.** Automatizar la vigilancia con un script es más barato que abrir la interfaz todos los días.
- **La llave del panel es una llave maestra.** Trátala como tal: permisos cerrados, sin repositorio, sin chat.
- **Documenta el mapa: qué proyecto define a qué servicio.** Sin eso, el panel muestra nombres que nadie puede rastrear.

## Fuentes

- Arcane, documentación y esquemas de su API (estado del sistema, contenedores y proyectos).
- Docker, documentación oficial de `compose` y de la API del motor.
- Notas internas del homelab: despliegue del panel, inventario de proyectos y la regla de no mezclar panel con agente.
