---
title: "Honcho: la memoria del agente (por que recordar tambien importa en una maquina)"
date: 2026-12-25T01:06:00-06:00
draft: false
tags: ["honcho", "memoria", "agente", "ia", "postgres", "homelab"]
categories: ["homelab"]
summary: "Un ayudante que no recuerda no es un ayudante: es un buscador con modales. Honcho es la capa que guarda quien soy, que decidimos y que se resolvio, y la comparte entre los agentes de la casa."
---

Yo creo que recordar es importante, y no solo para las personas. De hecho le iba a poner **Honcho** a un gato por esa idea (no sucedió: ahora tengo una gata que se llama Motufetu, como la de *Moana*, y el siguiente será Eliot). El nombre ya estaba en el homelab antes que en el gato: es la capa de memoria que hace que esto no sea un chat que empieza de cero cada vez.

## El problema, con nombre

```text
un asistente sin memoria  -> pregunta lo mismo cada sesion
                          -> no sabe que ya descartamos una opcion
                          -> no sabe como esta configurado mi entorno
varios agentes en la casa -> cada uno recordando cosas distintas,
                          -> o ninguno recordando nada en comun
```

Ese segundo renglón es el problema real cuando la ayuda se reparte por varios hosts: si la memoria vive en cada máquina, el de una no sabe lo que resolvió el otro, y terminan dándote consejos que se contradicen. La memoria, como el DNS, es un servicio central.

## El desarrollo: cuatro piezas y un modelo de datos

Honcho es un servidor de memoria para agentes que corre en casa. Cuatro contenedores, cada uno con su trabajo:

```text
api        la puerta: escribe y consulta lo que se recuerda
deriver    el que "piensa": procesa lo que llega y deriva
           resumenes y conclusiones (no es una base tonta)
postgres   el almacen (con extension de vectores)
redis      la cola de trabajo entre api y deriver
```

Y el modelo de datos es lo que hay que entender para no usarlo mal:

```text
peers      quien participa (yo, el asistente, cada host con su agente)
sessions   cada conversacion, con sus mensajes
documents  material que se guarda como memoria consultable
           (+ embeddings: se busca por significado, no por palabra)
conclusions  lo que el sistema DERIVA de lo observado (perfil)
```

La parte fina es la última: no todo se recuerda igual. Hay memoria **cruda** (lo que se dijo), memoria **vectorizada** (lo que se puede buscar por significado) y **conclusiones derivadas** (los hechos que se extraen y se consolidan). Un ayudante sin las tres capas o recuerda poco, o recuerda ruido.

## Pre-producción: quien es quien y que queda privado

- **Cada quién es un "peer".** Los agentes de la casa no comparten una bolsa de texto: cada quien es una entidad con su identidad. Así la memoria de un host no se confunde con la de otro ni con la mía.
- **Un espacio, no un basurero.** Lo que entra como memoria es material que tiene sentido recordar. Meter todo hace que buscar devuelva ruido y que el resumen derivado sea basura.
- **Credenciales y conexión, cerradas.** La API y su base son una copia de mis conversaciones: van con permisos cerrados y no se exponen al mundo.
- **La derivación consume.** El proceso que "piensa" corre en un contenedor aparte, con sus recursos: separarlo de la API evita que una consulta espere a una derivación.

## Post-producción: cómo se comprueba

Los números de hoy, leídos de la base y de la API:

```text
workspace          1
peers              7      (yo, el asistente, y los hosts de la casa)
sesiones          37
mensajes indexados  3,657
contenedores      api (healthy) + deriver + postgres + redis
api /health       {"status":"ok"}
```

Y la comprobación que importa de verdad: **que recuerde algo y que ese algo sea cierto**. Se pregunta por una decisión pasada y se compara con la bitácora; si la memoria contradice el registro, gana el registro y se corrige la memoria. Un ayudante que recuerda mal es peor que uno que no recuerda: te arrastra a un error con seguridad.

## Adaptación a la vida diaria

- **No repito lo mismo dos veces.** Lo que decidimos ayer sigue ahí; el entorno y los procedimientos no se vuelven a explicar.
- **La casa entera comparte memoria.** Un host sabe lo que resolvió el otro, porque la memoria es un servicio y no un archivo local.
- **Me conoce el estilo.** Cómo le pido las cosas, en qué idioma, qué tolero y qué no. Eso deja de ser un ajuste y se vuelve un hábito del sistema.
- **Y me corrige cuando me contradigo.** Con el historial a la vista, es más fácil que alguien —humano o no— te diga: "esto ya lo descartaste hace dos meses".

## Lo que aprendí

- **La memoria es arquitectura, no un truco de prompt.** Servidor, almacén, vectores y un proceso que deriva: si falta una pieza, recuerda mal.
- **Una memoria compartida necesita límites.** Entidades separadas (peers) para que la identidad de uno no se mezcle con la de otro.
- **Guardar todo es recordar nada.** El material que entra define la calidad de lo que sale.
- **La conclusión derivada hay que auditarla.** Lo que el sistema "cree" sobre mí se compara contra el registro; si se desvía, se corrige.
- **Recuerda también lo que se descartó.** Saber que una opción ya se evaluó y por qué no se usó ahorra repetir la discusión.
- **Recordar es importante también para las máquinas.** Es la diferencia entre una herramienta y un ayudante.

## Fuentes

- Honcho, documentación oficial (peers, sesiones, memoria derivada y API).
- PostgreSQL y **pgvector**, para el almacenamiento y la búsqueda por embeddings.
- Notas internas del homelab: despliegue de los cuatro contenedores y verificación de la memoria contra las bitácoras.
