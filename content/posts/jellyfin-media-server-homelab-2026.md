---
title: "Jellyfin en el homelab: por qué dejé de copiar películas a un USB"
date: 2026-12-25T00:26:00-06:00
draft: false
tags: ["jellyfin", "media", "zfs", "vaapi", "docker", "homelab"]
categories: ["homelab"]
summary: "El problema no era tener películas: era verlas. Copiar a un USB, buscar el archivo, pasarlo a la tele. Jellyfin convirtió 7 TB de archivos sueltos en un catálogo que cualquiera de la casa abre desde su pantalla."
---

El día que monté Jellyfin fue el día que dejé de pelear con los archivos. Antes de eso, ver una película en la tele era una ceremonia: bajar el archivo, revisar el formato, copiarlo a un USB, adivinar si el reproductor de la tele leía el códec, y repetir cuando no. El problema nunca fue **tener** el contenido: era **verlo**, en la pantalla que yo quería, sin pasar por mi computadora.

## El problema, con nombre

```text
contenido creciendo en discos, en carpetas sueltas
quiero verlo en la tele, en el telefono, en la tablet
quiero que mi familia lo vea sin pedirme la PC
quiero seguir bajando cosas sin rearmar la biblioteca
```

Eso es un clásico: la biblioteca existe, pero no hay catálogo, no hay carátulas, no hay "continuar viendo", y para compartirla tienes que prestar tu equipo. Lo que quería era el comportamiento de un servicio de streaming, pero con **mis** archivos y en **mi** red.

## El desarrollo: Jellyfin y su almacenamiento

Jellyfin es el servidor de medios libre: catálogo con portadas, sinopsis, subtítulos, reanudar donde quedaste, y clientes para casi cualquier cosa (TV, navegador, telefono, Android TV). Corre como contenedor en el nodo que tiene el almacenamiento grande, así que el archivo nunca atraviesa la red dos veces: se lee donde vive.

La decisión que más importa en un servidor de medios no es el software, es **dónde vive cada cosa**. Quedaron tres montajes distintos, y el tercero es el que casi todos aprenden a golpes:

```text
biblioteca    el pool grande con el media (GB a TB)
configuracion la base, los usuarios y las caratulas
transcodificacion  un disco APARTE, solo para trabajo temporal
```

**El caché de transcodificación no va en el pool del media.** Transcodificar escribe y borra cientos de megabytes en ráfagas: si eso cae en el mismo pool donde lees la película, peleas contigo mismo (lecturas del media contra escrituras temporales), y si el pool es ZFS, además te comes churn innecesario. Un disco chico y barato dedicado a eso separa la paja del trigo.

Y la otra decisión: **aceleración por hardware**. Sin GPU dedicada, el iGPU Intel hace el trabajo con VAAPI. Pasas el dispositivo de video al contenedor y el perfil de transcode queda en:

```text
HardwareAccelerationType   vaapi
VaapiDevice                /dev/dri/renderD128
EnableHardwareEncoding     true
```

Sin eso, una sola sesión que transcodifica te pone un núcleo al 100%. Con eso, la tele reproduce mientras el nodo apenas se inmuta. No es un adorno: es la diferencia entre "no se puede usar en dos pantallas" y "úsalo en las que quieras".

## Pre-producción: la carpeta decide si parece catálogo o basurero

Aquí está el 90% del resultado. Jellyfin no adivina: lee el **nombre de la carpeta**. Si el archivo se llama `peli_1080_lat_HD.mp4` en una carpeta suelta, te sale un cuadrado gris sin carátula. La convención que quedó:

```text
Peliculas/<Titulo (Año)>/<archivo>.mkv
Series/<Titulo>/Season 01/<S01E01 ...>.mkv
Anime/...   Documentales/...   Descargas/...
```

Y una biblioteca por **concepto**, no por disco: películas, series, anime, documentales. Eso hace que el catálogo se navegue como se piensa, no como quedaron los archivos.

De ahí salieron también dos reglas de operación que valen más que la config:

- **Nada entra sin nombre correcto.** Renombrar después es el doble de trabajo y rompe el "continuar viendo".
- **Los archivos gigantes se reemplazan.** Un archivo con bitrate de cine en casa no se ve mejor en un telefono o en una tele 1080, pero come el doble de disco. Cuando un título desbalanceaba la biblioteca, se volvió a bajar en una versión más razonable y se cambió el archivo pesado —que de paso libera y hace que la colección quepa.

## Post-producción: lo que se verifica

Un servidor de medios no se juzga por que arranque, se juzga por lo que **tiene indexado y lo que reproduce**. Lo medido hoy:

```text
Jellyfin        12.4.0  (nombre del servidor: "Vega's | Streaming")
Biblioteca      5823 videos   ·   7.0 TB
  Series        3780
  Peliculas     1024
  Anime          833
  Documentales   186
Transcode       VAAPI sobre el iGPU Intel, con encoding por HW
Usuarios        4
Admin           gestionados por la web de administracion
```

Los 7 TB son **dato real**, no configuración escondida: cuando me quedé sin espacio lo revisé y no había snapshots ni reservas que reclamar. Un servidor de medios es un problema de **capacidad** disfrazado de problema de software; se resuelve eligiendo qué entra, no ajustando parámetros.

## Adaptación a la vida diaria

- **La tele tiene la app.** El Android TV abre Jellyfin y no hay que copiar nada. Se encendió la tele y ahí está la biblioteca.
- **Cada quien con su cuenta.** Se ven sus propias sesiones, su reanudar, sus subtítulos. Ya no es "vámonos a la computadora de papá".
- **Bajar algo y que aparezca.** El nuevo archivo entra a su carpeta, el servidor lo detecta, y en minutos está en el catálogo. El descargador y el servidor se llevan bien.
- **El navegador tambien sirve.** Para una película rápida en el telefono, no hay que instalar nada.
- **La TV en vivo vive aparte.** El tuner con canales y guía no es parte de este servidor; ese es su propio servicio y su propio post.

## Lo que aprendí

- **El caché de transcode va fuera del pool de media.** Si no, te saboteas solo.
- **VAAPI no es opcional en hardware viejo.** El encoding por HW es lo que hace que convivan dos o tres sesiones.
- **La nomenclatura es la mitad del trabajo.** Carátulas, sinopsis y "continuar viendo" dependen de que la carpeta se llame bien.
- **Los archivos pesados no dan lo que cuestan.** Para 1080, un bitrate razonable se ve igual y libera el doble de disco.
- **Quedarse sin espacio no se arregla con parámetros.** Antes de tocar ZFS, revisa que no haya snapshots y cuenta los archivos: casi siempre es capacidad, no configuración.

## Fuentes

- Jellyfin, documentación oficial (hardware acceleration y estructura de biblioteca) — `jellyfin.org/docs/`.
- Jellyfin, repositorio del servidor — `github.com/jellyfin/jellyfin`.
- Notas internas del homelab: convenciones de organización de la biblioteca y verificación del servicio.

## Antes de esto: Emby y la estación de trabajo

Jellyfin no fue el primer intento. Mucho antes de que esto fuera un homelab con nodos, el servidor era **una sola estación de trabajo con Arch Linux**, y ahí probé **Emby** primero: lo instalé local, armé la biblioteca y me dediqué a entender lo que de verdad importa en un servidor de medios —de dónde tomaba las películas, cómo se comportaba la reproducción directa, y en qué plataformas estaba disponible el cliente. Después migré a **Jellyfin**, también local en esa misma máquina.

Esa etapa de prueba es la que me dejó las decisiones de hoy: qué se reproduce directo y qué se transcodifica, por qué la organización de carpetas manda, y por qué no quiero que la biblioteca dependa de un servicio de terceros. Cuando el homelab creció, el servidor de medios no cambió de filosofía: solo se mudó a un contenedor con el almacenamiento grande detrás.
