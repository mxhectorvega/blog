---
title: "Emby primero: el inicio del servidor de medios (y el camino a Jellyfin)"
date: 2024-06-12T21:30:00-06:00
draft: false
tags: ["historia", "emby", "jellyfin", "media", "cronica"]
categories: ["homelab"]
summary: "Sexta cronica: cuando el servidor murio, todo se mudo a la estacion de trabajo. Ahi probe Emby, arme la primera biblioteca y empezo el servidor de medios que hoy sostengo. Fecha aproximada."
---

El ProLiant murió —era extremadamente viejo— y con eso todo se mudó a la **estación de trabajo**, la AMD donde jugaba y donde tenía emuladores de Nintendo Switch. Ahí, entre juegos, apareció mi primer servidor de medios. Y no fue Jellyfin: fue **Emby**.

## Por qué Emby primero

Por la razón menos romántica: **era lo que estaba ahí**. Emby existía desde antes, era sólido, y en ese momento lo que yo quería no era discutir licencias ni filosofía: quería ver mis películas en la tele y en el teléfono sin copiar archivos a un USB.

Lo instalé **local en la estación** —que en ese entonces corría Arch— y me puse a hacer lo que hay que hacer: armar la biblioteca. Y ahí descubrí que el 90% del trabajo de un servidor de medios no es el software:

```text
el software    se instala en una tarde
la biblioteca  el nombre de la carpeta, el año, la calidad
  del archivo, los subtitulos... ahi esta el trabajo
```

## Lo que aprendí armando la primera biblioteca

- **La carpeta manda.** Si el archivo se llama `peli_1080_lat_final(2).mkv`, el servidor te muestra un cuadrado gris. El nombre correcto es lo que hace que todo lo demás funcione.
- **Ves dónde se va el disco.** Los archivos "de cine en casa" no se ven mejor en un teléfono, pero pesan el doble. Aprender eso me ahorró terabytes después.
- **La reproducción directa contra la transcodificación.** Entender por qué un archivo se reproduce sin esfuerzo y otro pone la máquina a sudar es lo que después decide todo el diseño.
- **Y que un servidor de medios se juzga por lo que reproduce**, no por lo bonito del panel.

## El cambio a Jellyfin (y por qué no es este post)

Cuando llegó el momento de elegir en serio —porque el servidor iba a crecer y a mudarse a un contenedor con el almacenamiento grande detrás— migré a **Jellyfin**. La razón es la misma de siempre en el homelab: quedarme con la pieza libre, que no depende de una licencia ni de un plan.

Esa decisión está contada completa en su propio post, que es la continuación natural de esta crónica.

## Lo que salió de aquí

```text
Emby local en la estacion   ->  el primer catalogo con caratulas
   (esta cronica)
Jellyfin en contenedor      ->  el servidor de medios del homelab de hoy
   (post aparte, con las decisiones: VAAPI, cache de
    transcodificacion fuera del pool, nomenclatura)
```

Y así se cierra el arco de esta crónica: el disco de Ubuntu en un estéreo terminó, años después, en un servidor de medios con catálogo, transcode por hardware y accesos para toda la familia.

## Ver también

- [Capitulo anterior: el primer servidor, un HP ProLiant regalado](/posts/primer-servidor-hp-proliant-nextcloud-cronica-2023/)
- [La continuacion: Jellyfin en el homelab](/posts/jellyfin-media-server-homelab-2026/) — donde esta todo el detalle tecnico.
- [Del portatil viejo a ZFS en el host](/posts/truenas-proxmox-zfs-host-historia-2026/) — el siguiente salto despues de esto.
