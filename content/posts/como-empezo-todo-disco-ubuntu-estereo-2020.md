---
title: "Cómo empezó todo: un disco de Ubuntu en la bandeja del estéreo"
date: 2020-01-14T08:00:00-08:00
draft: false
tags: ["historia", "linux", "arch", "dwm", "hackintosh", "nextcloud", "homelab"]
categories: ["homelab"]
summary: "El primer video del canal es del 14 de enero de 2020 y marca el inicio real de mi vida con Linux. Pero la historia empieza antes: con un disco que puse en un estereo creyendo que era musica, y con un hermano que me dijo que era un sistema operativo."
---

El primer video de este canal es del **14 de enero de 2020**. Para cualquiera es un video más de jailbreak; para mí es la marca de cuándo esta afición dejó de ser curiosidad y se volvió oficio. Y para entender lo que vino después hay que empezar antes. Empieza con un disco que puse en un estéreo.

## El disco que no tenía tracks

Mi hermano mayor llegó un día a la casa con un disco —amarillo, café y rojo, con un logo redondo rodeado de bolitas— que decía **Ubuntu**. Venía de su escuela, o de sus amigos de informática; nunca supimos con certeza de dónde. En la casa no teníamos computadora propia, así que hice lo único razonable para quien no sabe qué tiene entre las manos: **lo puse en la bandeja del estéreo** para ver qué música traía.

No traía un solo track. Le dije a mi hermano, y él me contestó la frase que me acompaña desde entonces: *«eso es un sistema operativo, no música»*.

Ahí no pasó nada más. Solo quedó la semilla, en esos años en los que la tele era *Dragon Ball Z* y una computadora en casa todavía era un lujo.

## De dónde vengo (y por qué importa)

Nací el 30 de enero de 1989. Mis padres son de clase trabajadora: empleados de gobierno, casa propia, cristianos, de los que se levantan temprano y hacen sacrificios para que a sus hijos no les falte nada. De ahí saqué las dos cosas que explican todo lo que viene después: **la costumbre de resolver con lo que hay** y la terquedad de no quedarme con un «no se puede».

A los 18 me casé. A los 19 ya era papá. En lugar de frenarme, eso me puso prisa: quería una vida mejor y la quería hacer yo. Hoy soy marino militar —fui infante de marina seis años— y tengo tres hijos. Todo lo que cuento aquí salió de los huecos de esa vida: turnos, guardias, casa. Y creo que eso explica por qué le tengo tanta manía a lo que no funciona: el tiempo libre era poco y no se podía desperdiciar en cosas que se rompen solas.

## El bachillerato: el LiveCD que sonaba raro

En el bachillerato técnico industrial tomé la especialidad de informática. Ya tenía computadora propia con Windows y varios compañeros usaban Linux, así que pedí una copia: un CD grabado, quemado desde la PC con Linux de un compañero de clase.

Arrancó como **LiveCD** —sin instalar nada— y al iniciar sesión hizo un sonido raro, como de safari. Todavía lo recuerdo. Y ahí cayó la ficha de algo que ya había visto sin registrarlo: en un cibercafé trabajaban con **Linux Mandrake**, y mi hermano Antonio también había pasado por Mandrake y por Ubuntu. El sistema llevaba años cruzándose en mi camino y yo apenas me enteraba.

Pasé semanas experimentando: **VirtualBox** para probarlo dentro de Windows, después instalaciones en el disco, después **Slax** por USB, después herramientas para auditar redes WiFi —que es lo que hace todo el que llega ahí a esa edad—. Pero nunca lo usé como sistema principal. Windows seguía siendo mi casa, y lo terminé dejando.

Ese fue el patrón de esos años: **Windows para trabajar, Linux para curiosear**. Y así habría seguido si no hubiera aparecido un problema concreto.

## La pandemia: los iPhone me devolvieron a Linux

Llegó 2020 y con el encierro llegó mi obsesión de ese momento: liberar, hacer bypass, quitar el bloqueo de iCloud de los iPhone. Y me topé con un muro que me cambió la vida técnica: **o tenías macOS, o pagabas en Windows aplicaciones medio dudosas** que seguramente terminaban llenando la máquina de virus.

No quería ninguna de las dos. Así que investigué, y apareció el **hackintosh**: hacer que macOS corriera sobre hardware de PC. Tenía una **HP EliteDesk de aluminio, pesada**, y me puse a leer y a intentar hasta memorizar el procedimiento: cómo montar el arranque, qué versión de macOS aguantaba ese equipo, y hasta cómo actualizar un MacBook real con versiones no soportadas.

Justo cuando tenía el hackintosh estable haciendo triquiñuelas con el iPhone, leí lo que me faltaba leer: **en Linux el bypass era más fácil todavía**, y en los iPhone anteriores bastaba un jailbreak. Ahí se juntaron las dos historias: el sistema que había visto de niño y el problema que traía entre manos.

Aprendí jailbreak leyendo foros —los foros son el mejor maestro que hay— hasta llegar a mi primera distribución de verdad: **Manjaro con KDE**, que se parecía a Windows 10 por esa barra de tareas gruesa. Ese fue el gancho.

## De Manjaro a Arch: la pantalla negra que me enseñó más que el escritorio bonito

No tardé en caer en los grupos de Telegram de esa distribución, y ahí empezó el rosario de siempre: que la base era **Arch**, que era más ligera, que consumía menos recursos, que el soporte de paquetes era mucho más abierto, que podías correr kernels distintos y paquetes mucho más nuevos.

Migré. Y migré a lo bruto: **una pantalla negra, sin entorno gráfico**, con una sola idea en la cabeza, sacarle jugo a los **8 GB de RAM**.

Buscando cómo, encontré los gestores de ventanas de mosaico y me quedé con **dwm (suckless)**. Con eso no solo tenía sistema: **podía editar video en post-producción** en esa máquina. Ya había subido uno o dos videos, así que esa noticia me cayó como un regalo.

De ahí no paré: pasé por los muchos *window managers* que hay, aprendí a personalizarlos, a **leer código ajeno, entenderlo y editarlo para ver qué cambiaba** —y a veces romperlo— hasta conseguir una configuración concreta y estable, que no se cayera cada vez que la tocaba. Eso me llevó también a buscar distribuciones hechas para un uso específico, como **BlackArch o Kali**, y de ahí al espiral del **distrohopping**. A nadie se lo deseo: es el cuento de nunca acabar. Pero salí, y salir fue la señal de que ya había aprendido lo que tenía que aprender.

## El gaming y las máquinas virtuales

El siguiente giro fue el gaming. Compré el **AMD Desktop Kit 4700S** —con sus propios problemas, que son otro capítulo— y volví a experimentar con distribuciones, pero ahora **virtualizadas**, con `libvirt` y `virt-manager` sobre QEMU/KVM. Fue el momento en que dejé de romper mi sistema para probar cosas y empecé a hacerlo dentro de una caja.

## El primer servidor: un HP ProLiant regalado

Un día me regalaron un **servidor HP ProLiant ultra viejo**. Con él monté mi primer servidor **sin cabeza**, con **Nextcloud**, buscando la independencia: mis archivos en casa y no en la nube de otro.

Y aquí toca la parte que hoy me da un poco de vergüenza y que cuento porque es la verdad: era un inculto en la materia. **Abría los puertos, o ponía la IP del servidor en DMZ**, y lo exponía a internet para entrar desde fuera con el servicio de DNS dinámico que aceptaba el módem del proveedor. Funcionaba. Y era una puerta abierta. Esa etapa es exactamente la razón por la que hoy todo lo que publico pasa por un túnel con autenticación y no por reglas de redirección: no lo hago por moda, lo hago porque ya sé cómo se ve ese error desde el otro lado.

El servidor murió, porque era extremadamente viejo. Y entonces llegaron las primeras pruebas con **Emby** —no Jellyfin, Emby— sobre la estación de trabajo AMD, la misma donde jugaba con emuladores de Nintendo Switch. Ese es el verdadero comienzo de mi servidor de medios, mucho antes de que existiera el homelab que hoy mantengo.

## El hilo completo

Mirando para atrás, todo esto fue un problema jalando del siguiente:

```text
un disco de Ubuntu en un estereo        (la semilla, sin computadora en casa)
  -> LiveCD en el bachillerato          (sin adoptarlo: Windows era mi casa)
    -> la pandemia y los iPhone         (necesitar macOS para el bypass)
      -> hackintosh en una HP vieja     (leer y leer hasta memorizarlo)
        -> Manjaro KDE                  (el gancho: se parecia a Windows)
          -> Arch con pantalla negra    (8 GB de RAM y dwm)
            -> window managers, BlackArch, Kali, distrohopping
              -> gaming con maquinas virtuales  (libvirt/QEMU, AMD 4700S)
                -> HP ProLiant + Nextcloud      (primer servidor, y mis
                                                 primeros puertos abiertos)
                  -> Emby en la estacion AMD    (inicio del media server)
                    -> portatiles como servidores, TrueNAS, Proxmox, ZFS
                       (lo que hoy es el homelab)
```

Nada de esto fue un plan. Fue necesidad, curiosidad y terquedad, en ese orden.

## Lo que aprendí

- **El azar pone la semilla, la curiosidad decide.** Un disco en un estéreo no hizo nada; hacer la pregunta correcta años después, sí.
- **Los problemas te llevan a los sistemas, no al revés.** No fue «me gustó Linux»: necesitaba resolver algo concreto y Linux resultó ser el camino.
- **La pantalla negra enseña más que el escritorio bonito.** Cuando no hay entorno gráfico, aprendes qué es de verdad un sistema.
- **Leer código ajeno y romperlo es un método.** Editar para ver qué cambia es la forma más rápida de entender; que se rompa es parte del precio.
- **El distrohopping es una etapa, no un destino.** Salir de ahí significa que ya aprendiste lo que tenías que aprender.
- **La máquina virtual cambió mi relación con el sistema.** Probar dentro de una caja dejó de costarme el equipo de trabajo.
- **La lección que más caro me costó:** exponer algo abriendo puertos funciona, hasta que entiendes lo que hiciste. Todo lo que publico hoy va por túnel y con autenticación por eso, no por comodidad.
- **El contexto no es adorno.** Empecé esto siendo papá a los 19, con turnos encima. Que el tiempo era escaso explica mi manía por lo que funciona y mi impaciencia con lo que se rompe solo.

## Ver también

- [Capitulo 1 de la cronica: Manjaro KDE, el gancho](/posts/manjaro-kde-el-gancho-cronica-2020/)
- [Mi primer video: checkra1n en Windows con subsistema Ubuntu](/posts/checkra1n-windows-subsistema-ubuntu-video-2020/) — el 14 de enero de 2020, el inicio de esta cronología.
- [Del portátil viejo a ZFS en el host: por qué dejé TrueNAS](/posts/truenas-proxmox-zfs-host-historia-2026/) — dónde desembocó todo esto años después.
- [Jellyfin: por qué dejé de copiar películas a un USB](/posts/jellyfin-media-server-homelab-2026/) — la continuación del capítulo de Emby.
- [Instalar bspwm compilando en Arch](/posts/instalar-bspwm-arch-compilando-video-2020/) — la época de los window managers, documentada.
- [Instalar FreeBSD con dwm](/posts/instalar-freebsd-dwm-video-2020/) y [OpenBSD con dwm](/posts/instalar-openbsd-dwm-video-2020/) — a dónde me llevó buscar sistemas ligeros.
