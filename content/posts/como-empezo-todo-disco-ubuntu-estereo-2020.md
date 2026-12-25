---
title: "Cómo empezó todo: un disco de Ubuntu en la bandeja del estéreo"
date: 2026-12-25T01:10:00-06:00
draft: false
tags: ["historia", "linux", "arch", "dwm", "hackintosh", "nextcloud", "homelab"]
categories: ["homelab"]
summary: "Mi primer video fue del 14 de enero de 2020, pero esto empezó antes: con un disco de Ubuntu que puse en un estereo creyendo que era musica, y con un hermano que me dijo que era un sistema operativo."
---

Mi primer video en este canal fue del **14 de enero de 2020**, y marcó cuándo esta afición dejó de ser curiosidad y se volvió oficio. Pero la historia empezó antes, con un disco que puse en un estéreo.

## El disco que no tenía tracks

Mi hermano mayor llevó un día a la casa un disco —amarillo, café y rojo, con un logo redondo rodeado de bolitas— que decía **Ubuntu**. Venía de su escuela o de sus amigos de informática; nunca supimos de dónde con certeza. En la casa no había computadora propia, así que hice lo único que se me ocurrió: **lo puse en la bandeja del estéreo** para ver qué música traía.

No traía un solo track. Le dije a mi hermano y me contestó la frase que me acompañó desde entonces: *«eso es un sistema operativo, no música»*.

No pasó nada más. Quedó la semilla, en los años en que la tele era *Dragon Ball Z* y una computadora en casa todavía era un lujo.

## De dónde vengo

Nací el 30 de enero de 1989. Mis padres fueron de clase trabajadora: empleados de gobierno, casa propia, cristianos, de los que se levantaban temprano y se sacrificaban para que a sus hijos no les faltara nada. De ahí saqué dos cosas: **resolver con lo que había** y no quedarme con un «no se puede».

A los 18 me casé y a los 19 fui papá. Eso, en lugar de frenarme, me puso prisa. Después fui marino militar —infante de marina seis años— y tuve tres hijos. Todo lo que cuento aquí salió de los huecos de esa vida: turnos, guardias, casa.

## El bachillerato: el LiveCD que sonaba raro

En el bachillerato técnico industrial tomé la especialidad de informática. Ya tenía computadora propia con Windows y varios compañeros usaban Linux, así que pedí una copia: un CD grabado, quemado desde la PC de un compañero de clase.

Arrancó como **LiveCD** y al iniciar sesión hizo un sonido raro, como de safari. Ahí cayó la ficha de algo que ya había visto sin registrarlo: en un cibercafé usaban **Linux Mandrake**, y mi hermano Antonio también había pasado por Mandrake y por Ubuntu. El sistema llevaba años cruzándose en mi camino y yo apenas me enteraba.

Pasé semanas experimentando: **VirtualBox**, instalaciones en el disco, **Slax** por USB, herramientas para auditar redes WiFi. Pero nunca lo usé como sistema principal: Windows seguía siendo mi casa y lo terminé dejando. El patrón de esos años fue simple: **Windows para trabajar, Linux para curiosear**.

## La pandemia: los iPhone me devolvieron a Linux

Llegó 2020 y el encierro me puso en otra cosa: liberar iPhone, hacer bypass, quitar el bloqueo de iCloud. Y me topé con un muro: **o tenías macOS, o pagabas en Windows aplicaciones medio dudosas**.

No quise ninguna de las dos. Investigué y apareció el **hackintosh**: hacer que macOS corriera sobre hardware de PC. Tenía una **HP EliteDesk de aluminio, pesada**, y leí y probé hasta memorizar el procedimiento: cómo montar el arranque, qué versión aguantaba ese equipo, y hasta cómo actualizar un MacBook con versiones no soportadas.

Cuando ya tenía el hackintosh estable, leí lo que me faltaba: **en Linux el bypass era más fácil todavía**, y en los iPhone anteriores bastaba un jailbreak. Ahí se juntaron las dos historias: el sistema que vi de niño y el problema que traía entre manos.

Aprendí jailbreak leyendo foros hasta llegar a mi primera distribución de verdad: **Manjaro con KDE**, que se parecía a Windows 10 por esa barra de tareas gruesa. Ese fue el gancho.

## De Manjaro a Arch: la pantalla negra

Caí en los grupos de Telegram de esa distribución, y ahí empezó el rosario: que la base era **Arch**, que era más ligera, que los paquetes eran más nuevos. Migré, y migré a lo bruto: **una pantalla negra, sin entorno gráfico**, con una sola idea, sacarle jugo a los **8 GB de RAM**.

Buscando cómo, encontré los gestores de ventanas de mosaico y me quedé con **dwm**. Con eso no solo tenía sistema: **podía editar video en post-producción** en esa máquina. Ya había subido uno o dos videos, así que esa noticia me cayó como un regalo.

De ahí no paré: personalicé *window managers*, **leí código ajeno, lo edité para ver qué cambiaba** y rompí cosas hasta lograr una configuración estable. Busqué distribuciones hechas para un uso específico, como **BlackArch o Kali**, y caí en el espiral del **distrohopping**. Salí de ahí, y salir fue la señal de que ya había aprendido lo que tenía que aprender.

## El gaming y las máquinas virtuales

El siguiente giro fue el gaming: compré el **AMD Desktop Kit 4700S** y volví a probar distribuciones, pero ahora **virtualizadas**, con `libvirt` y `virt-manager` sobre QEMU/KVM. Ahí dejé de romper mi sistema para probar cosas y empecé a hacerlo dentro de una caja.

## El primer servidor: un HP ProLiant regalado

Un día me regalaron un **servidor HP ProLiant viejo**. Con él monté mi primer servidor **sin cabeza**, con **Nextcloud**: mis archivos en casa y no en la nube de otro.

Y aquí toca la parte que me daba vergüenza y que cuento porque es la verdad: **abría los puertos, o ponía la IP del servidor en DMZ**, para entrar desde fuera con el DNS dinámico del módem del proveedor. Funcionaba. Y era una puerta abierta. Por eso hoy todo lo que publico pasa por un túnel con autenticación y no por reglas de redirección.

El servidor murió, porque era muy viejo. Y llegaron las pruebas con **Emby** —no Jellyfin, Emby— sobre la estación de trabajo AMD, la misma donde jugaba con emuladores. Ahí empezó mi servidor de medios, mucho antes del homelab que mantengo hoy.

## El hilo

Todo esto fue un problema jalando del siguiente:

```text
disco de Ubuntu en un estereo   (la semilla, sin computadora en casa)
  -> LiveCD en el bachillerato  (sin adoptarlo)
    -> pandemia y iPhone        (necesitar macOS)
      -> hackintosh             (leer y leer hasta memorizarlo)
        -> Manjaro KDE          (el gancho)
          -> Arch + dwm         (8 GB de RAM)
            -> window managers, BlackArch, distrohopping
              -> gaming virtualizado (libvirt/QEMU, AMD 4700S)
                -> HP ProLiant + Nextcloud  (y mis primeros puertos abiertos)
                  -> Emby en la estacion AMD
                    -> portatiles, TrueNAS, Proxmox, ZFS (el homelab de hoy)
```

## Lo que me quedó

- **El azar puso la semilla, la curiosidad decidió.** El disco no hizo nada; hacer la pregunta correcta años después, sí.
- **Los problemas me llevaron a los sistemas, no al revés.** No fue «me gustó Linux»: necesitaba resolver algo y Linux resultó ser el camino.
- **La pantalla negra enseñó más que el escritorio bonito.** Sin entorno gráfico aprendí qué es de verdad un sistema.
- **La lección más cara:** exponer abriendo puertos funcionó, hasta que entendí lo que había hecho. Por eso hoy todo va por túnel y con autenticación.

## Ver también

- [Capitulo 1 de la cronica: Manjaro KDE, el gancho](/posts/manjaro-kde-el-gancho-cronica-2020/)
- [Mi primer video: checkra1n en Windows con subsistema Ubuntu](/posts/checkra1n-windows-subsistema-ubuntu-video-2020/) — el 14 de enero de 2020.
- [Del portátil viejo a ZFS en el host: por qué dejé TrueNAS](/posts/truenas-proxmox-zfs-host-historia-2026/) — dónde desembocó todo esto.
- [Jellyfin: por qué dejé de copiar películas a un USB](/posts/jellyfin-media-server-homelab-2026/) — la continuación del capítulo de Emby.
- [Instalar bspwm compilando en Arch](/posts/instalar-bspwm-arch-compilando-video-2020/) — la época de los window managers.
- [Instalar FreeBSD con dwm](/posts/instalar-freebsd-dwm-video-2020/) y [OpenBSD con dwm](/posts/instalar-openbsd-dwm-video-2020/).
