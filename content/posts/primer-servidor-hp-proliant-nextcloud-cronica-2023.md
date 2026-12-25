---
title: "El primer servidor: un HP ProLiant regalado y un Nextcloud mal expuesto"
date: 2023-10-05T21:00:00-06:00
draft: false
tags: ["historia", "servidor", "nextcloud", "seguridad", "cronica"]
categories: ["homelab"]
summary: "Quinta cronica: el primer servidor sin cabeza, montado en un HP ProLiant viejo con Nextcloud, y la verdad incomoda de como lo expuse a internet. Fecha aproximada."
---

Un día me regalaron un **servidor HP ProLiant ultra viejo**. Y con ese trasto empezó lo que hoy es un homelab: **mi primer servidor sin cabeza**, con **Nextcloud**, buscando una cosa muy simple: **independencia**. Mis archivos en mi casa, no en la nube de otro.

## Qué buscaba y qué monté

```text
querer    mis archivos en casa, con mi propio servicio
hardware  un servidor viejo, regalado, ruidoso, con discos chicos
software  Nextcloud (nube privada: archivos, contactos, calendario)
acceso    sin monitor: todo por red (headless)
```

Ese fue mi primer servicio "de verdad": una máquina que no usaba nadie frente a ella, sirviendo a los demás. Y el aprendizaje no vino de instalarlo, vino de lo que hice después.

## La parte que hoy cuento con vergüenza

Era un inculto en la materia, y lo digo sin adornos: **abría los puertos, o ponía la IP del servidor en DMZ**, para poder entrar desde fuera usando el servicio de DNS dinámico que aceptaba el módem del proveedor.

Funcionaba. Entrabas desde cualquier lado con tu nombre de dominio. Y era, literalmente, **una puerta abierta a mi red**: el DMZ no filtra nada, le entrega al dispositivo todo el tráfico que llega de internet.

## Por qué esta crónica existe

Porque esa etapa explica cómo hago las cosas hoy, y no es casualidad:

```text
entonces   abrir puertos / DMZ            -> funciona y expone todo
hoy        tunel + autenticacion          -> funciona y expone lo que yo digo
```

Todo lo que publico hoy pasa por un **túnel** con **autenticación** delante, no por reglas de redirección en el módem. No lo hago por moda ni por protocolo: lo hago porque ya sé cómo se ve ese error desde el otro lado, y no quiero volver a esa versión de mí.

## Lo que aprendí (y me costó)

- **Exponer es fácil; acotar es el trabajo.** Abrir funciona. Decidir *qué* expones, y detrás de qué llave, es la diferencia.
- **El DMZ es la opción más cómoda y la más tonta.** Cómoda porque no hay que pensar en reglas; tonta porque no hay nada entre internet y el servicio.
- **Headless te obliga a entender la red.** Sin monitor, todo depende de que el nombre resuelva y el paquete llegue.
- **Un servidor regalado se muere, y está bien.** El de esta crónica murió por viejo. Pero lo que aprendí montándolo es lo que después me hizo montar el homelab completo.

## Lo que salió de aquí

El servidor murió. Y con él, llegó la mudanza de todo esto a la estación de trabajo: ahí probé **Emby** —no Jellyfin, Emby— y ahí empezó mi servidor de medios, mucho antes de que existiera el homelab que mantengo hoy. Ese es el capítulo siguiente.

## Ver también

- [Capitulo anterior: el gaming y las maquinas virtuales](/posts/gaming-maquinas-virtuales-libvirt-cronica-2023/)
- [Capitulo siguiente: Emby en la estacion AMD (y el camino a Jellyfin)](/posts/emby-jellyfin-estacion-amd-cronica-2024/)
- [Nextcloud: nube privada desde Fedora Silverblue](/posts/nextcloud-nube-privada-desde-fedora-silverblue-podman-p-2022/) — la version que ya usaba podman.
