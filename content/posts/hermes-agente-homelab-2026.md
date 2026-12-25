---
title: "Hermes: no es una IA, es el que me ayuda a llevar las ideas hasta el final"
date: 2026-12-25T01:03:00-06:00
draft: false
tags: ["hermes", "agente", "ia", "automatizacion", "homelab", "skills"]
categories: ["homelab"]
summary: "Lo que queria no era un chat que sabe cosas: era un ayudante que aprende de MI entorno, me explica a mi nivel y empuja una idea hasta dejarla funcionando, publicada, administrada y mantenida. Esto es lo que hay montado y lo que puede hacer hoy."
---

Este post es distinto. Los demás son de servicios; este es del que ayuda con los servicios. Y empieza con una distinción que para mí es la importante: **lo que tengo no es un buscador con modales, es un ayudante que trabaja sobre mi infraestructura**.

Un chat normal sabe del mundo. Este sabe de **mi casa**: qué nodo está cargado, cómo está configurado mi firewall, qué procedimiento funcionó la última vez, y qué se rompió cuando lo hicimos de otra manera. Eso no es una capacidad del modelo: es una arquitectura, y es lo que he venido construyendo.

## El problema, con nombre

```text
una idea no termina cuando "entiendes" el concepto
  -> hay que desarrollarla, probarla, reforzarla
  -> repotenciarla, optimizarla, publicarla
  -> administrarla, mantenerla, y si sirve: comercializarla
y yo no tengo un equipo detras para cada una de esas etapas
```

El cuello de botella nunca fue la idea. Fue **empujarla hasta el final** sin perder el hilo y sin volver a investigar lo mismo la próxima vez. Y un segundo problema, más sutil: que quien te ayuda **te explique a tu nivel**, no con un muro de jerga que terminas aceptando sin entender.

## El desarrollo: memoria, procedimientos y flota

Tres piezas hacen que un modelo se vuelva un ayudante que acumula:

```text
1 memoria     quien soy yo, como es mi entorno y que se decidio
              (persiste entre sesiones: no arranca de cero)
2 procedimientos  cada cosa que resolvimos queda escrita como
              receta (imperativo, con las trampas incluidas)
3 flota       varios hosts con su propio agente, que se hablan
              entre si para repartirse el trabajo
```

La pieza 2 es la que cambia la vida. No es "aprendió": es que **lo dejamos escrito**. Cuando resolvemos algo difícil —por qué un DNS devolvía NXDOMAIN, por qué un contenedor se saltaba el filtro, cómo se apaga limpio un mundo de Minecraft— queda una receta con la trampa anotada. La próxima vez no se redescubre.

Números de hoy, medidos en mi instalación:

```text
procedimientos escritos     181  (en 29 areas)
extensiones instaladas        7
tareas programadas            4  (2 activas: guardia de credencial
                                 cada 15 min y contenido del sitio
                                 todos los dias a las 9)
bitacoras propias            20
flota                        varios hosts, agentes que se mandan
                             trabajo entre ellos
```

La pieza 3 es la que más me gusta: los agentes de la casa **se coordinan**. Un host puede pedirle a otro que revise, ejecute o confirme algo, y el resultado vuelve. En la práctica: revisas algo desde el teléfono y el trabajo se reparte por la red.

## Qué hace hoy, sin adornos

- **Administra el homelab.** Auditorías de infraestructura y red, DNS, firewall, nodos, respaldos; y no "opina": mide el estado real de los servicios antes de tocar nada.
- **Construye y publica.** Varios posts de este blog los redactamos juntos: yo dirijo y corrijo, él busca la historia en mis propias bitácoras, escribe, verifica y publica. Igual con mis sitios públicos.
- **Automatiza lo repetitivo.** Hay tareas programadas: una vigila credenciales cada 15 minutos, otra refresca el contenido destacado del sitio cada mañana.
- **Trabaja el teléfono y OBS.** Captura de pantalla y grabación del celular, transmisión a las herramientas de video, y arreglos de rendimiento en la máquina de trabajo.
- **Resuelve lo que no es de sistemas.** Documentos, presentaciones, cuentas: no se limita a la terminal.
- **Explica a mi nivel.** Esto es lo que menos se ve y más se agradece: cuando no entiendo algo, no me suelta el manual; me lo cuenta como se lo contaría a alguien que quiere entenderlo de verdad.

## Pre-producción: las reglas que se décidieron antes

- **Inventario antes de proponer.** Antes de armar un plan, se revisa lo que ya existe (versiones reales, configuración, credenciales, historial). Evita proponerme lo que ya tengo o lo que ya se descartó.
- **Documentación oficial antes de tocar.** Cuando digo "revisa los docs", se para la acción, se lee la fuente, y después se toca. Sin adivinar formatos.
- **Secretos con disciplina.** Credenciales en archivos con permisos cerrados; nunca en el chat, nunca en la línea de comandos.
- **Aviso antes de lo riesgoso.** Lo irreversible se dice primero, sin adornos.
- **Acción, no planes.** Si se puede hacer, se hace; el dato pedido va arriba y el proceso después.

## Post-producción: cómo se comprueba

- **Los procedimientos se prueban corriendo.** Una receta que no se puede ejecutar no vale: se corre y se verifica el resultado real.
- **El registro queda.** Cada cambio importante queda escrito en una bitácora, con lo que se hizo y cómo se revierte.
- **Se mide, no se supone.** Cuando algo "se siente rápido", se mide. Y si el número contradice la impresión, gana el número.
- **La memoria se audita.** Un ayudante que recuerda mal es peor que uno que no recuerda: por eso las notas se podan y se corrigen.

## Mi visión con esto (que es lo que quiero que quede claro)

No lo veo como una IA que consulto. Lo veo como un **ayudante que aprende por mí y me devuelve el aprendizaje entendible**, que me ayuda a desarrollar una idea hasta lograrla y, después, a reforzarla, repotenciarla y optimizarla; a publicarla, administrarla y mantenerla; y por qué no, a comercializarla. Es la diferencia entre tener una idea en la cabeza y tener un sistema que la empuja hasta el final.

Y eso es lo que llevamos un par de años construyendo, pieza por pieza, casi siempre documentada en este mismo blog.

## Lo que aprendí

- **Un agente sin memoria es un chat.** Lo que lo vuelve útil es que sabe de mi entorno y no arranca de cero cada vez.
- **El procedimiento escrito es el activo.** El código va y viene; la receta con la trampa anotada se queda.
- **La flota multiplica.** Varios agentes que se hablan reparten el trabajo mejor que uno solo muy fuerte.
- **Medir siempre, suponer nunca.** Y si el dato contradice a la intuición, el dato gana.
- **Lo riesgoso se avisa antes.** No después, y no con adornos.
- **Que te expliquen a tu nivel no es un lujo.** Es la diferencia entre usar algo y entenderlo.
- **Lo que no se documenta, se repite.** Y repetir es lo caro.

## Fuentes

- Hermes Agent, documentación oficial del agente y sus herramientas.
- Mi propia bitácora del homelab (los procedimientos y las bitácoras que alimentan a los agentes).
- Notas internas: inventario de procedimientos, extensiones, tareas programadas y el esquema de la flota.
