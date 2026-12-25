---
title: "El panel del homelab: por qué descarté Homarr y me quedé con Homepage"
date: 2026-12-25T00:54:00-06:00
draft: false
tags: ["homepage", "homarr", "panel", "dashboard", "glances", "homelab"]
categories: ["homelab"]
summary: "Con veinte servicios ya no bastaba una lista de enlaces: queria estado. Desplegue Homarr, lo medi contra lo que necesitaba y lo descarte con razones concretas. Estas son."
---

Un homelab crece hasta que un día te das cuenta de que tienes veinte servicios y ninguno a la vista. Ese fue el problema real: no era "no sé dónde está", era **no sé si está vivo**. Una lista de enlaces no te dice qué nodo está cargado, qué contenedor se cayó a las 4 de la mañana, ni cuánto disco le queda al pool. Para eso hace falta un panel, y elegirlo es una decisión de arquitectura, no de gusto.

## El problema, con nombre

```text
20+ servicios, cada uno con su URL y su puerto
apagones silenciosos: un contenedor muerto que nadie ve
recursos repartidos en varios nodos, sin vista conjunta
y ganas de que cualquier pantalla de la casa lo muestre
```

Yo quería el formato de **tarjetas por métrica** —una tarjeta por recurso, con su gráfico y sus umbrales de aviso y crítico—, no una cuadrícula de iconos bonitos. Y quería que el panel mostrara el **estado**, no solo el enlace.

## El desarrollo: desplegar, medir y descartar

Hice lo que casi nadie hace: monté el candidato completo, lo configuré siguiendo su documentación oficial, lo comparé contra lo que necesitaba, y **lo desinstalé con razones escritas**. Ese documento de decisión es el que vale más que el panel mismo.

Los motivos del descarte, concretos:

- **El formato visual no era replicable.** Lo que quería (tarjeta por métrica con gráfico y umbrales) es el formato de otra herramienta; el candidato solo tiene bloques fijos que no se subdividen por métrica.
- **Los medidores no salen del hipervisor.** Los gráficos de CPU, RAM y temperatura no los da Proxmox: exigen instalar una integración aparte **en cada nodo**. Cuatro nodos = cuatro integraciones encima de las cuatro del hipervisor.
- **Una integración por widget.** Documentado por el fabricante: la integración de Proxmox **solo acepta una a la vez**. Con nodos independientes (sin cluster) eso obliga a un widget por nodo y no existe vista conjunta.
- **Las credenciales tienen que "pasar la prueba".** El panel no guarda una integración hasta que su test de conexión tiene éxito, así que los servicios que piden llave propia quedaban **bloqueados**. El panel que sí uso los trae nativos y no exige ese paso.
- **Fricción de certificados.** El hipervisor usa su propia autoridad: sin copiar los certificados de cada nodo al panel, la prueba falla y la integración no se guarda.
- **Acomodo por API tedioso.** Sin ruta para borrar un elemento suelto, reacomodar exige reescribir el tablero completo; y cada movimiento valida contra el estado actual y devuelve conflicto si hay traslape.
- **Lo que ya estaba hecho.** El panel elegido ya estaba vestido con **bridges propios** alimentando sus widgets en el formato que quiero. Cambiar significaba rehacer eso a cambio de nada.

## Pre-producción: qué se quiere VER

Esta es la lección que me llevo: un panel se diseña **por lo que debe mostrar**, no por lo que puede mostrar.

```text
recursos   CPU, RAM, temperatura por nodo, con umbrales
servidores el estado de cada nodo y su almacenamiento
contenedores que esten arriba, y que se caiga lo que se caiga
servicios  lo de la casa: media, fotos, TV, DNS, el panel del clima
```

Lo que ya tenía y se aprovechó: el agente de métricas corriendo en los nodos (sin credenciales), que es la fuente de los medidores. Y lo que hubo que construir: **bridges propios** —piezas chicas que traducen la API de cada servicio a lo que el panel sabe leer— porque ningún panel integra tus servicios raros de fábrica.

## Post-producción: cómo se comprueba

- **Cada widget trae número, no "sin dato".** Un panel con tarjetas en N/D es peor que una lista de enlaces: te da la falsa sensación de que vigilas.
- **Lo que no aporta se quita.** Había una tarjeta que pintaba el conteo de episodios del servidor de medios; el número se calculaba igual, pero no aportaba. Se dejó de dibujar —sin tocar la API— y quedó respaldo del archivo.
- **El panel va detrás de un acceso autenticado.** No es una página pública: entra quien debe.
- **Se mide en el navegador real, no en el archivo.** Estilos computados y color de texto/fondo, porque el panel se sirve con su propio juego de variables y lo que se ve no siempre es lo que escribiste.

## Adaptación a la vida diaria

- **Una pantalla, toda la casa.** En el teléfono o en la tablet de pared: recursos arriba, servidores con sus estadísticas, contenedores, y luego los servicios.
- **Se ve el estado, no la intención.** Si un contenedor se cayó, se ve cayó; no hay que ir a preguntarle a la terminal.
- **Es la puerta de entrada.** Todo lo que ofrezco a la casa está a un clic desde ahí, con su ícono y su URL.
- **El formato es el que quería.** Tarjetas por métrica con umbrales, no una cuadrícula de logos.

## Lo que aprendí

- **Un panel se elige por lo que puede MOSTRAR.** Si no te da el formato que necesitas, no hay tema ni CSS que lo arregle.
- **Prueba el candidato de verdad y deja la decisión POR ESCRITO.** Desplegarlo, medirlo y desinstalarlo con razones evita repetir la discusión en seis meses.
- **Los medidores no salen del hipervisor.** Vienen de un agente aparte por nodo: cuéntalo en el costo antes de prometer un panel bonito.
- **Las integraciones con "test obligatorio" frenan todo.** Si tu servicio pide una llave que el panel no sabe probar, la integración no se guarda y no hay aviso.
- **Los servicios propios necesitan bridges.** Si tu ecosistema tiene piezas que ningún panel integra, la solución es una capa chica que traduzca su API.
- **Un panel que vigila tiene que estar vigilado.** Si no mides que los widgets traigan dato, terminas confiando en tarjetas vacías.

## Fuentes

- Homepage, documentación oficial (widgets, integraciones y personalización) — `gethomepage.dev`.
- Homarr, documentación oficial (integración de Proxmox, test de credenciales y API de tableros) — `homarr.dev`.
- Glances, documentación oficial (agente de métricas y sensores).
- Notas internas del homelab: el documento de decisión del panel, con los motivos del descarte y el inventario de lo que se conservó.
