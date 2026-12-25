---
title: "Home Assistant y las luces: por qué las saqué de la nube del fabricante"
date: 2026-12-25T00:36:00-06:00
draft: false
tags: ["home-assistant", "domotica", "tuya", "alexa", "local", "homelab"]
categories: ["homelab"]
summary: "Las luces respondían, pero por la nube del fabricante: 350 a 1000 ms y dependencia de internet ajeno. Estas son el porqué, las trampas y cómo quedo el control local con voz."
---

Las luces funcionaban. Ese es el detalle que enoja: no había una falla que arreglar, había una **dependencia** que no me gustaba. Encender la luz de la cocina pasaba por un servidor que no es mío, en otro país, con el internet de la casa de por medio. Cuando el proveedor se cae, tu casa se queda tonta. Ahí empezó el proyecto: quitar la nube del medio y dejar la casa respondiendo por sí misma.

## El problema, con nombre

```text
luces y aparatos que solo se controlan por la app del fabricante
latencia medida: 350 a 1000 ms entre orden y efecto
si se cae el internet: se cae el control
la voz (asistentes) tambien vivia en la nube del fabricante
y queria un panel propio, no la app de nadie
```

La app del fabricante no es un crimen: es un producto. El problema es cuando la casa **depende** de ella para una función tan básica como una luz. Y el segundo problema, más técnico: si controlo todo por la nube, cada acción es una ida y vuelta por internet, con latencia y con una sala de espera que no controlo.

## El desarrollo: control local, y después la voz

El camino general es siempre el mismo: **hablarle al aparato, no al servidor**. Eso significa obtener las llaves locales del dispositivo (la clave que usa su propio protocolo en la red) y meterlas a un servidor de casa que hable ese idioma. Con las llaves locales y el aparato en tu red, el control ya no pasa por internet:

```text
antes    tu app -> nube del fabricante -> internet -> aparato
ahora    panel/voz -> servidor de casa -> red local -> aparato
```

El resultado se siente de inmediato: la orden deja de tener ese medio segundo de duda. Y no es percepción: el tramo técnico bajó de **350–1000 ms** medidos contra la nube a **menos de 50 ms** en local.

La segunda mitad del problema es la **voz**, y aquí está la trampa que casi nadie cuenta: los asistentes nuevos aceptan el puente de otra marca solo en un puerto específico. Si tu servidor ya tiene ese puerto ocupado (como cualquier instalación que corre web y API), el asistente simplemente **no descubre nada** y no te dice por qué. La salida fue mover el servidor a su puerto clásico y dejar el puerto que el asistente espera para el **puente local** que emula el aparato de esa otra marca. Con eso, los asistentes ven los aparatos como si fueran del ecosistema que ya saben leer.

Lo que quedó funcionando, verificado aparato por aparato:

```text
7 luces    control LOCAL (sin nube del fabricante)
Mi Box     emparejada y controlable por voz
latencia   < 50 ms el tramo tecnico (antes 350-1000 ms)
voz        asistentes por el puente LOCAL, no por su nube
```

Y una lección de higiene que vale su peso en oro: al mover los aparatos de cuenta, el puente viejo del fabricante quedó **muerto pero presente**, generando entidades fantasma que ensuciaban el registro. Se eliminó el puente entero (con respaldo) y se limpiaron las entidades: menos ruido, menos piezas que se pueden caer.

## Pre-producción: llaves, identificadores y respaldos

Lo que se define antes de tocar nada:

- **Las llaves locales, guardadas bien.** Los identificadores y las llaves de cada aparato van a un archivo con permisos cerrados, nunca al repositorio ni al chat. Sin eso, no hay control local.
- **Identificadores limpios.** Cada aparato con su nombre real ("luz de la cocina", no `switch_1_2`). Un panel con nombres bonitos y entidades basura es un panel que nadie usa.
- **Respaldo antes de cada cambio.** Configuración respaldada con nombre y fecha, porque mover puertos y puentes rompe cosas de maneras creativas.
- **Un cambio a la vez.** Cuando mueves varios aparatos o varios puertos en paralelo, no sabes cuál rompió qué.

## Post-producción: qué se verifica (y no es "se ve bien")

Aquí está la parte que suele faltar en los tutoriales de domótica. Que un interruptor aparezca en el panel **no** significa que funcione. Lo que se prueba:

```text
prueba real   ordenar encender desde el servidor -> el aparato
              cambia fisicamente (no solo el icono en la app)
alcance       7 de 7 aparatos, cero fantasmas, cero duplicados
persistencia  sobrevive un reinicio completo del servidor
respaldos     configuracion con copia y nota de reversa
```

Después del orden final recibí el reporte que más vale: `7 de 7 aparatos en control local`, probados uno por uno con el aparato **cambiando de verdad**. Ese es el criterio. Todo lo demás es marketing de dashboard.

## Adaptación a la vida diaria

- **Control local sirve, no se nota.** La luz responde al instante. Ese es todo el resultado que buscas.
- **La voz sigue.** "Enciende la luz de la cocina" funciona, pero ahora la orden viaja por el puente local en vez de la nube del fabricante.
- **El panel es de la casa, no de un fabricante.** Integra las luces, las cámaras, los asistentes, la impresora y el clima —con el mismo dato del sistema meteorológico propio—, todo en una vista por cuarto.
- **Los cuartos se etiquetan una vez.** Las salas no viajan por el puente: se asignan en la app del asistente y con eso "apaga las luces de la sala" funciona como debe.
- **La tablet de pared es la pantalla principal.** El panel no es un experimento de escritorio: vive montado en la casa.

## Lo que aprendí

- **La nube de un fabricante no es el enemigo; la dependencia sí.** Control local no es ideología, es latencia y disponibilidad.
- **Las llaves locales son la pieza clave.** Sin ellas no hay atajo: todo lo demás se construye encima.
- **Los asistentes nuevos tienen una puerta angosta.** Si el puerto que esperan está ocupado, no descubren nada y no lo dicen. Revísalo antes de culpar al aparato.
- **Cuando cambias de cuenta, el puente viejo deja fantasmas.** Elimínalo completo, con respaldo, y limpia las entidades.
- **Verifica con el aparato, no con el icono.** El dashboard puede mentir; el foco encendido no.
- **Un dato, una fuente.** El clima del panel sale del mismo sistema meteorológico propio, no de una segunda vía: si el sistema corrige, el panel corrige.

## Fuentes

- Home Assistant, documentación oficial (integraciones y modo local) — `home-assistant.io/docs/`.
- Integración local para dispositivos Tuya (protocolo y llaves locales) — `github.com/make-all/tuya-local`.
- Emulación del puente de otra marca para asistentes por red local — `home-assistant.io/integrations/emulated_hue/`.
- Notas internas del homelab: migración a control local, puente de voz y verificación aparato por aparato.
