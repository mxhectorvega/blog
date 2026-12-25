---
title: "Immich: por qué las fotos de mi familia ya no viven en la nube de nadie"
date: 2026-12-25T00:49:00-06:00
draft: false
tags: ["immich", "fotos", "respaldo", "docker", "privacidad", "homelab"]
categories: ["homelab"]
summary: "El problema no era subir fotos: era que 374 GB de recuerdos de la familia vivieran en una cuenta ajena, con cuota y sin control. Immich los devolvió a casa, con app de telefono y busqueda por ML local."
---

De todos los servicios del homelab, este es el que menos se puede explicar con tecnicismos. Las fotos de una familia no son un dataset: son lo único que de verdad no se puede volver a descargar. Y estaban en la nube de una empresa, con cuota, con una cuenta como único punto de acceso, y con el "respaldo" dependiendo de que esa cuenta siguiera existiendo y siendo gratuita.

## El problema, con nombre

```text
fotos y videos de todos los telefonos de la casa
cuota de la nube ajena que se llena y se cobra
un solo punto de falla: la cuenta del fabricante
busqueda por persona, lugar u objeto... a cambio de
  regalarle el reconocimiento facial a un tercero
y "respaldo" que en realidad es sincronizacion: si borras
  en el telefono, se borra en todos lados
```

El detalle que más molesta: la nube del fabricante no es un respaldo, es una **sincronización**. Borras una foto en el telefono por error y desaparece de todos tus aparatos, porque "la verdad" vive en la nube. Un respaldo de verdad guarda a un lado lo que el teléfono ya soltó.

## El desarrollo: Immich, con el almacenamiento en casa

Immich es un servidor de fotos y videos autoalojado con app móvil: sube automáticamente desde el teléfono, arma álbumes, hace miniaturas y reconocimiento **en local**. Corre como varios contenedores —servidor, base de datos, caché y un servicio de aprendizaje automático— porque el trabajo pesado (reconocer caras, buscar objetos) va aparte y se puede apagar sin apagar las fotos.

Lo que quedó, medido hoy:

```text
Immich       v3.4.2
Contenido    14,675 activos  (12,183 fotos · 2,492 videos)
Almacen   374 GB
Usuarios  3 (una cuenta por persona de la casa)
Álbumes   105
```

Y la decisión de arquitectura que hace todo lo demás fácil: **el almacenamiento grande está detrás del servidor de fotos**, no en el teléfono. Los teléfonos son la entrada; la biblioteca vive donde hay discos y respaldo.

## Pre-producción: política antes que copia

Antes de subir un solo archivo, hay que decidir tres cosas que casi todos deciden después (y por eso acaban con dos bibliotecas y cero respaldos):

- **Dónde vive.** La biblioteca va al almacenamiento grande, con respaldo propio. No al disco del contenedor, no a la memoria del telefono.
- **Cómo sube.** Cada teléfono con su cuenta y su copia automática. Tres teléfonos, tres cuentas, cero "mándame esa foto".
- **Qué es respaldo y qué es espejo.** La nube del fabricante se queda **como respaldo de iCloud Fotos** —dos destinos distintos— y no al revés. La biblioteca de casa no depende de ella.

Y algo que en Immich es ventaja real: el reconocimiento y la clasificación corren **en tu máquina**. La búsqueda por persona o por objeto no le manda tus fotos a nadie. Ese fue, junto con la cuota, el argumento que cerró la decisión.

## Post-producción: cómo se verifica

- **Los números cuadran.** Activos vs. espacio en disco: si el conteo no crece cuando alguien sube fotos, la app está fallando silenciosamente en algún teléfono (lo clásico: sin batería, sin red, o con permisos de fondo revocados).
- **El servicio de ML es prescindible.** Se reinicia sin tirar la biblioteca; saberlo separa un problema de "fotos" de un problema de "búsqueda".
- **La base de datos es la que manda.** Las fotos son archivos, pero el índice vive en la base: **se respalda la base con la misma disciplina que los archivos**, porque una biblioteca sin índice es un montón de JPEGs.
- **El backup del teléfono se prueba en el teléfono.** Se borra una foto del carrete y se verifica que la copia ya estaba arriba. Sin esa prueba, "tengo respaldo" es una creencia.

## Adaptación a la vida diaria

- **Cada quien entra con su cuenta y ve lo suyo.** Sin pedirme el disco ni la computadora.
- **Álbumes compartidos.** Las fotos de un evento se juntan en un álbum y las ve quien deba verlas, desde su propio teléfono.
- **Buscar es de verdad buscar.** Se busca por rostro o por contenido sin mandar nada a un servidor ajeno.
- **La cuota desapareció como problema.** El espacio lo pongo yo, con discos que crecen cuando yo decido, no cuando la empresa cambia de plan.
- **Convive con la nube del fabricante, sin depender de ella.** Los iPhone siguen con iCloud Fotos como respaldo, y la biblioteca de casa es el destino principal. Dos destinos, ninguna sorpresa.

## Lo que aprendí

- **Sincronización no es respaldo.** Si borrar en un aparato borra en todos, no tienes respaldo: tienes un espejo.
- **El almacenamiento manda la arquitectura.** Empieza por dónde van a vivir los archivos; lo demás se acomoda.
- **El ML local cambia la conversación.** La búsqueda por rostro deja de ser "regalar datos" y pasa a ser "una función de mi servidor".
- **La base de datos es parte del respaldo.** Sin índice, las fotos son archivos sueltos y un fin de semana de trabajo.
- **Prueba el respaldo en el aparato que lo genera.** El teléfono es donde se decide si la copia existe.
- **Un servicio que la familia usa no se juzga por qué tan bonito es el panel, sino por no dar problemas.** Aquí el criterio es que nadie pregunte cómo se usa.

## Fuentes

- Immich, documentación oficial (arquitectura, copia desde el móvil, respaldo y restauración) — `immich.app/docs/`.
- Immich, repositorio del servidor — `github.com/immich-app/immich`.
- Notas internas del homelab: despliegue en contenedores, conteos de biblioteca y verificación del respaldo.
