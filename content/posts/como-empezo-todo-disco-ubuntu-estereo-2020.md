---
title: "Cómo empezó todo: un disco de Ubuntu en la bandeja del estéreo"
date: 2020-01-14T20:57:55-08:00
draft: false
tags: ["historia", "linux", "arch", "dwm", "hackintosh", "nextcloud", "homelab"]
categories: ["homelab"]
summary: "El primer video del canal es del 14 de enero de 2020 y marca el inicio real de mi vida con Linux. Pero la historia empieza antes: con un disco que puse en un estereo creyendo que era musica, y con un hermano que me dijo que era un sistema operativo."
---

El primer video de este canal es del **14 de enero de 2020** (checkra1n en Windows, preparando un subsistema de Ubuntu). Para cualquiera es un video más de jailbreak; para mí es la marca de cuándo esto dejó de ser curiosidad y se volvió oficio. Pero la historia no empieza ahí. Empieza con un disco que puse en un estéreo.

## El disco que no tenía tracks

Mi hermano mayor llegó un día a la casa con un disco —amarillo, café y rojo, con un logo redondo y bolitas en la orilla— que decía **Ubuntu**. Venía de su escuela o de sus amigos de informática; nunca lo supimos bien. En la casa no teníamos computadora propia, así que hice lo único lógico para alguien que no sabía qué era eso: **lo puse en la bandeja del estéreo** para ver qué música traía.

No traía ningún track. Le dije a mi hermano, y él me contestó la frase que me acompaña desde entonces: *\"eso es un sistema operativo, no música\"*.

Ahí no pasó nada más. Pero quedó la semilla, y me tocó ver ese sistema por primera vez en esos años en los que la tele era *Dragon Ball Z* y una computadora en casa era un lujo.

## El bachillerato: el LiveCD que sonaba raro

En el bachillerato técnico industrial tomé la especialidad de informática. Ya tenía mi propia computadora con Windows, y varios compañeros usaban Linux. Pedí una copia: un CD grabado, quemado desde la PC con Linux de un compañero de clase.

Arrancó como *LiveCD* —sin instalar nada— y al iniciar sesión hizo **un sonido raro, como de safari**, que todavía recuerdo. En ese momento cayó la ficha de algo que ya había visto sin registrarlo: en un cibercafé usaban **Linux Mandrake**, y mi hermano Antonio también había pasado por Mandrake y Ubuntu. El sistema llevaba años cruzando mi camino y yo apenas me enteraba.

Pasé semanas experimentando: **VirtualBox** para probar dentro de Windows, luego instalaciones en el disco, luego **Slax** por USB, luego cosas para auditar redes WiFi (que es lo que hace todo el que llega ahí a esa edad). Pero nunca lo usé como sistema principal: Windows seguía siendo mi casa. Lo terminé dejando.

## La pandemia: los iPhone me devolvieron a Linux

En 2020, encerrado en casa, estaba en otra cosa: liberar, hacer bypass, quitar el bloqueo de iCloud de los iPhone. Y me topé con un muro que cambió mi vida técnica: **o tenías macOS, o pagabas en Windows aplicaciones medio dudosas** que seguro terminaban llenando la máquina de virus.

No quería ninguna de las dos. Así que investigué, y apareció el **hackintosh**: hacer que macOS corriera sobre hardware de PC. Tenía una **HP EliteDesk de aluminio, pesada**, y me puse a leer y a intentar hasta memorizar el procedimiento: cómo montar el arranque, qué versión de macOS aguantaba ese equipo, y hasta cómo actualizar un MacBook real con versiones no soportadas.

Cuando por fin tenía el hackintosh estable haciendo triquiñuelas con el iPhone, leí lo obvio: **en Linux hacer el bypass era más fácil todavía**, y en los iPhone anteriores bastaba un jailbreak. Ahí se juntaron las dos historias.

Aprendí jailbreak leyendo foros —los foros son el mejor maestro que hay— hasta llegar a mi primera distribución de verdad: **Manjaro con KDE**, que se parecía a Windows 10 por esa barra de tareas gruesa. Ese fue el gancho.

## De Manjaro a Arch: la pantalla negra que me enseñó más que el escritorio bonito

No tardé en caer en los grupos de Telegram de esa distribución, y ahí empezó el rosario de siempre: que si la base era **Arch**, que si era más ligera, que consumía menos recursos, que el soporte de paquetes era mucho más abierto, que podías correr kernels distintos y paquetes mucho más nuevos.

Migré. Y migré a lo bruto: **una pantalla negra, sin entorno gráfico**, con la única idea de sacarle jugo a los **8 GB de RAM** que tenía.

Buscando cómo, encontré un entorno gráfico extremadamente ligero: un gestor de ventanas de mosaico, **dwm (suckless)**. Con eso no solo tenía sistema: **podía editar video en post-producción** en esa máquina. Yo ya había subido uno o dos videos, así que esa noticia me cayó como un regalo.

De ahí no paré: los *window managers*, sus muchos sabores, personalizarlos, **leer código ajeno, entenderlo, editarlo para ver qué cambiaba** —y a veces romperlo—, hasta que aprendí a tocar sin romper, con una configuración concreta y estable.

Y de ahí también caí en buscar distribuciones ya hechas para un uso específico, como **BlackArch o Kali**, hasta entrar al espiral del **distrohopping**. A nadie se lo deseo: es el cuento de nunca acabar. Salí de ahí.

## El gaming y las máquinas virtuales

El siguiente giro fue el gaming. Compré el **AMD Desktop Kit 4700S** (con sus propios problemas, que son otro capítulo) y volví a experimentar con distribuciones —pero ahora **virtualizadas**, con `libvirt` y `virt-manager` sobre QEMU/KVM. Ese fue el momento en que dejé de romper mi sistema para probar cosas y empecé a hacerlo dentro de una caja.

## El primer servidor: un HP ProLiant regalado

Un día me regalaron un **servidor HP ProLiant ultra viejo**. Y con él monté mi primer servidor **sin cabeza**, con **Nextcloud**, buscando la independencia: mis archivos en casa, no en la nube de otro.

Y aquí toca la parte que hoy me da un poco de vergüenza y que cuento porque es la verdad: era un inculto en la materia. **Abría los puertos, o ponía la IP del servidor en DMZ**, y lo exponía a internet para poder entrar desde fuera usando el servicio de DNS dinámico que aceptaba el módem del proveedor. Funcionaba. Y era una puerta abierta. Esa etapa explica por qué hoy todo lo que publico pasa por un túnel con autenticación y no por reglas de redirección.

El servidor se murió, porque era extremadamente viejo. Y llegaron entonces las primeras pruebas con **Emby** —no Jellyfin, Emby— sobre la estación de trabajo AMD, la misma donde jugaba con emuladores de Nintendo Switch. Ese es el verdadero comienzo de mi servidor de medios, mucho antes de que existiera el homelab que hoy mantengo.

## Lo que queda de esa historia

Mirando para atrás, el hilo es claro:

```text
un disco de Ubuntu en un estereo
  -> LiveCD en el bachillerato (sin adoptarlo)
    -> la pandemia y los iPhone (necesitar macOS)
      -> hackintosh en una HP vieja
        -> Manjaro KDE (el gancho)
          -> Arch con pantalla negra y dwm (8 GB de RAM)
            -> window managers, BlackArch, distrohopping
              -> gaming con maquinas virtuales (libvirt/QEMU)
                -> HP ProLiant + Nextcloud (primer servidor)
                  -> Emby en la estacion AMD
                    -> (el resto lo conoces: portatiles como
                        servidores, TrueNAS, Proxmox, ZFS)
```

Nada de eso fue planeado. Fue un problema jalando del siguiente: necesitaba macOS para algo, eso me llevó a Linux; Linux me llevó a querer un sistema ligero; el sistema ligero me llevó a entender el código; entender el código me llevó a montar servicios; los servicios me llevaron a **quererlos en casa**; y tenerlos en casa me llevó al homelab.

## Lo que aprendí

- **El azar importa, pero la curiosidad decide.** Un disco en un estéreo no hizo nada; hacer la pregunta correcta después, sí.
- **Los problemas te llevan a los sistemas, no al revés.** No \"me gustó Linux\": necesitaba resolver algo y Linux era el camino.
- **La pantalla negra enseña más que el escritorio bonito.** Cuando no hay entorno gráfico, aprendes qué es un sistema.
- **Leer código ajeno y romperlo es un método.** Editar para ver qué cambia es la forma más rápida de entender, aunque se rompa.
- **El distrohopping es una etapa, no un destino.** Salir de ahí es la señal de que ya aprendiste lo que tenías que aprender.
- **La caja de arena cambió mi relación con el sistema.** Virtualizar me dejó experimentar sin sacrificar el equipo de trabajo.
- **Y la lección que más caro me costó:** exponer abriendo puertos funciona, hasta que te das cuenta de lo que hiciste. Hoy todo pasa por tunel y autenticacion, y no por comodidad, sino por haber aprendido de esa versión de mí.

## Ver también

- [Mi primer video: checkra1n en Windows con subsistema Ubuntu](/posts/checkra1n-windows-subsistema-ubuntu-video-2020/) — el 14 de enero de 2020, el inicio de esta cronología.
- [Del portátil viejo a ZFS en el host: por qué dejé TrueNAS](/posts/truenas-proxmox-zfs-host-historia-2026/) — dónde desembocó todo esto años después.
- [Jellyfin: por qué dejé de copiar películas a un USB](/posts/jellyfin-media-server-homelab-2026/) — la continuación del capítulo de Emby.
- [Instalar bspwm compilando en Arch](/posts/instalar-bspwm-arch-compilando-video-2020/) — la época de los window managers, documentada.
- [Instalar FreeBSD con dwm](/posts/instalar-freebsd-dwm-video-2020/) y [OpenBSD con dwm](/posts/instalar-openbsd-dwm-video-2020/) — a dónde me llevó buscar sistemas ligeros.
