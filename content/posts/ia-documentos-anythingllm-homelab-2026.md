---
title: "La IA que responde sobre mis documentos (y no sale de casa)"
date: 2026-12-25T01:02:00-06:00
draft: false
tags: ["anythingllm", "rag", "ia", "documentos", "privacidad", "homelab"]
categories: ["homelab"]
summary: "No queria otra IA de chat: queria una que responda sobre MIS documentos, en mi servidor, y que no mezcle un ambito con otro. Asi quedo, con los numeros medidos."
---

El día que entendí la diferencia, cambió mi forma de trabajar con documentos. No quería un chat que "sabe cosas": quería algo que **responda sobre lo que yo tengo**. Y quería que ese material no saliera de mi casa. Eso tiene nombre —recuperación sobre tus propios documentos— y tiene su propia infraestructura: un servidor, una base de vectores y una forma de separar ámbitos.

## El problema, con nombre

```text
1  encontrar "donde decia esto" en mis documentos: buscar a mano
2  una IA publica responde con lo que sabe del mundo, no con lo mio
3  y subir mis documentos a la nube de otro: el contenido sale de casa
4  mezclar ambitos: que un documento de un tema contamine las
   respuestas de otro que no tiene nada que ver
```

El punto 4 es el que casi todo mundo salta y luego sufre: cuando metes todos tus documentos en un solo montón, la IA empieza a responder con pedazos del documento equivocado. Separar no es estética, es precisión.

## El desarrollo: servidor propio y espacios separados

El motor es un servidor de IA autoalojado con interfaz web, que indexa tus documentos y responde sobre ellos. La arquitectura que importa:

```text
servidor        en la casa, no en la nube de otro
espacios        uno por ambito, con sus documentos adentro
base de vectores  los documentos se parten en fragmentos y se
                  indexan; la busqueda no es por palabra, es
                  por significado
modelo          el que tu decidas: local o remoto, tu eliges
```

Los espacios separados son la decisión más útil. Cada ámbito tiene sus documentos y sus conversaciones; una pregunta en un espacio no arrastra material de otro. Es la diferencia entre "un asistente que sabe de tu trabajo" y "un montón de PDFs respondiendo cosas raras".

## Pre-producción: qué se indexa y qué no

- **Decidir el alcance antes de subir.** No todo entra: lo que entra es lo que quieres que la IA pueda citar. Un documento que no quieres que se cite, no se sube.
- **Un espacio por ámbito, desde el principio.** Reorganizar después es reindexar, y reindexar cuesta.
- **El modelo, con conciencia del costo.** Tanto el vectorizado (indexar) como el responder consumen; elegir entre un modelo local y uno remoto es una decisión de costo y de privacidad, y se toma antes, no cuando llega la factura.
- **La llave de la aplicación, protegida.** La interfaz tiene usuarios y su API; es una puerta a tus documentos, como cualquier otra.

## Post-producción: cómo se comprueba (con números)

Lo que verifiqué hoy en mi instalación:

```text
espacios de trabajo        5   (uno por ambito)
conversaciones           106
hilos                     38
documentos indexados      17
fragmentos en la base  4,182   (la biblioteca de vectores)
usuarios                   2
invocaciones del agente   16
peso de la base          7.8 MB
```

Y la comprobación que de verdad importa: **preguntar y verificar contra el documento**. Si la respuesta no se puede citar del documento indexado, el sistema está alucinando o indexó basura — y con números a la vista, eso se detecta.

## Adaptación a la vida diaria

- **Preguntar en vez de buscar.** "¿Dónde decía esto?" deja de ser una tarde de abrir carpetas.
- **Todo desde el navegador.** Desde el teléfono o desde la computadora, con mi cuenta.
- **El contenido no sale de casa.** Es el punto de haberlo montado: el material vive en mi servidor y la indexación también.
- **Ámbitos limpios.** Lo de un tema no se cuela en las respuestas de otro, y eso se nota en la calidad de las respuestas.

## Lo que aprendí

- **Separar por ámbito es la mitad del resultado.** El montón único es la causa número uno de respuestas raras.
- **Indexar es construir una biblioteca.** Los fragmentos vectorizados son el índice; si está mal, todo lo de arriba lo está.
- **Verifica contra el documento.** Si no puedes señalar de dónde salió la respuesta, no la uses.
- **La privacidad se diseña, no se promete.** Que el servidor esté en casa es lo que hace que el documento no viaje.
- **Elegir modelo es elegir costo.** Local o remoto cambia dos cosas a la vez: la privacidad y la factura.
- **Reorganizar después cuesta.** Los espacios se piensan antes de subir el primer documento.

## Fuentes

- AnythingLLM, documentación oficial (espacios de trabajo, proveedores de modelo, vectorización y API).
- Notas internas del homelab: despliegue del servidor, política de ámbitos separados y verificación con números de la base.
