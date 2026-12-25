---
title: "TV en vivo dentro de Jellyfin: por qué tuve que escribir un puente"
date: 2026-12-25T00:47:00-06:00
draft: false
tags: ["jellyfin", "hls", "iptv", "mpeg-ts", "python", "homelab"]
categories: ["homelab"]
summary: "Poner un M3U en Jellyfin no basta: los CDN rotan la URL, cifran el segmento y el reproductor lee cada corte como fin de canal. Tuve que escribir un puente que normaliza, relaya y vigila."
---

Este es el post donde confieso que el camino corto no existe. Quería ver canales de TV en vivo dentro de Jellyfin —sin antena, sin suscripción, en la misma app donde veo las películas— y la receta de internet dice que basta con pegarle una lista M3U al tuner. Lo pegué. Se cayó a los dos minutos. Y ahí empezó un proyecto de código que hoy es un puente completo, con pruebas y todo.

## El problema, con nombre

Los canales existen y las listas también. El problema es que **una lista M3U es un folleto, no un stream**:

```text
la URL del master rota      el CDN cambia el enlace a media transmision
los segmentos van cifrados  AES-128: hay que traer la llave aparte
el encabezado cambia        los parametros de sesion se acaban solos
la guia (EPG) es otro mundo  el M3U trae canales, no programacion
y Jellyfin no perdona       un corte se lee como FIN DE CANAL
```

Ese último renglón es el que rompe todo. Un reproductor normal reintenta; un tuner espera continuidad. Sin algo en medio que mantenga el flujo vivo, la pantalla se congela con "el canal terminó".

## El desarrollo: un pipeline y un relé

El puente tiene dos mitades que hacen trabajos distintos: una **ordena el catálogo cada cierto tiempo**, y la otra **mantiene el flujo vivo cuando alguien sintoniza**.

El pipeline, por lotes:

```text
1 INGESTA     lee listas M3U/HLS propias y publicas, mas la guia
2 VALIDACION  ffprobe por stream: codec, resolucion, bitrate, si vive
3 NORMALIZACION  limpia nombres, deduplica por id, asigna grupos
4 GUIA (EPG)  arma el XMLTV desde fuentes publicas y mapea ids
5 PUBLICACION  deja los artefactos: /playlist.m3u  /epg.xml
```

Dos decisiones de diseño que valen más que el código: **corre por lotes** (una corrida pobre no sobrescribe los artefactos buenos) y **resuelve la guía aparte** (el M3U da canales; la programación viene de otras fuentes y se mapea por id).

El relé es la mitad difícil. Cuando llega una petición de canal, el relé **no reenvía la URL del CDN**: la abre, la entiende y la vuelve a servir, para que Jellyfin vea un HLS estable:

```text
colchon de 3 segmentos    absorbe el jitter del origen
descifra AES-128          trae la llave y arma el segmento limpio
elige la mejor variante   no la primera: la de mayor bitrate
re-resuelve el master     cuando el CDN rota la URL, sin cortar
monitor de salud          tras 2 fallos seguidos, da de baja el canal
                          con backoff — y lo vuelve a probar luego
```

## Los bugs que sí me costaron

Esta es la parte que no sale en los tutoriales, y la que deja el post con valor.

- **El token global de un CDN no sirve para varios canales.** El mismo token se compartía entre pipeline, monitor y relé; cuando el CDN detecta la misma sesión en canales distintos, la cierra. La solución: **cada relé acuña su propio token por canal**.
- **Playlist vacío no es canal muerto.** Cuando el origen devuelve la lista sin segmentos o con `ENDLIST`, hay que re-resolver el master **de inmediato**; esperar el watchdog significa segundos de pantalla negra que no eran necesarios. Y el watchdog bajó de 25 s a 4 s, con guarda de colchón.
- **El error de verdad era otro.** Con el relé entregando bytes limpios, el reproductor seguía pausándose. La causa: el stream salía con **dos programas** en el mismo transporte (dos PAT/PMT). `ffmpeg -v error` lo marcaba (`error while decoding MB`). No era el token ni el CDN: era filtrar el segundo programa. Esa clase de bug solo se ve midiendo el TS, no mirando el reproductor.

Y la lección de método: **la prueba de extremo a extremo cazó dos bugs que la suite con mocks no vio** —una variable sin inicializar en el modo de comprobación en vivo, y un `return` dentro de un `finally` que se comía las excepciones del pipeline. Los dos con prueba de regresión.

## Pre-producción: qué entra y qué no

- **Un catálogo, no un volcado.** La lista se carga completa (hoy **203 canales**), pero los que se publican son los que de verdad se quieren usar. Un tuner con 200 canales de los cuales 180 son basura es un tuner que nadie abre.
- **Guía mapeada por identificador.** Sin el `tvg-id` casando con el XMLTV, la programación se ve vacía aunque el canal funcione.
- **Código con estándares y pruebas.** El proyecto se armó como paquete: varios módulos, suite de pruebas, y el flujo E2E sobre un HLS generado con `ffmpeg` servido localmente. Se publica con licencia abierta.

## Post-producción: cómo se comprueba

El puente expone su propio estado, y eso es lo que se mira:

```text
GET /health   {"status":"ok","version":"0.5.2","canales":203,
               "activos":203,"pipeline":false,
               "last_pipeline":"2026-12-25T05:19:32+00:00"}
GET /playlist.m3u   el tuner que Jellyfin consume
GET /epg.xml        la guia que Jellyfin consume
```

Y el punto clave de la arquitectura: **Jellyfin no apunta al CDN, apunta al puente.** Su tuner es la playlist del puente y su guía es el XMLTV del puente. Si mañana cambia un CDN, se toca el puente y la pantalla no se entera.

## Adaptación a la vida diaria

- **Los canales nacionales, todos los días.** La app de la casa tiene TV en vivo junto con las películas, sin equipo extra.
- **Guía real.** Se ve qué está al aire y qué sigue, como en cualquier tele.
- **Una sola pantalla.** No hay una app para el streaming y otra para las pelis: es el mismo servidor y la misma biblioteca.
- **El mantenimiento es invisible.** El pipeline corre por su cuenta y el usuario solo ve el canal.

## Lo que aprendí

- **Un M3U no es un stream.** Entre el folleto y la pantalla hay que poner un relé que entienda el protocolo.
- **Hazlo por capas y por lotes.** Una corrida que falla no debe tirar lo que ya estaba bien.
- **Mide el transporte, no la pantalla.** El bug del doble programa no se ve en el reproductor: se ve en el TS.
- **Las pruebas E2E pagan la fiesta.** Los mocks te dan confianza; el flujo real te da los bugs.
- **La sesión es por canal.** Compartir un token entre canales es un cierre de sesión garantizado.
- **Lo que se publica, se cuida.** Artefactos buenos no se sobrescriben con corridas pobres, y el estado se expone para poder vigilancia.

## Fuentes

- RFC **8216**, HTTP Live Streaming (segmentos, cifrado `EXT-X-KEY`).
- ISO/IEC **13818-1**, MPEG-2 Transport Stream (PAT/PMT y por qué dos programas en un mismo TS rompen al lector).
- Repositorio del puente (código abierto): `github.com/mxhectorvega/jellyfin-livetv-bridge`.
- ffmpeg/ffprobe y Jellyfin, documentación oficial de tuner M3U y guía XMLTV.
