---
title: "Retrogames en el homelab: por qué monté RomM y cómo acabó jugando mi hijo"
date: 2026-12-25T00:25:00-06:00
draft: false
tags: ["retrogames", "romm", "emulacion", "emulatorjs", "docker", "homelab"]
categories: ["homelab"]
summary: "El problema nunca fue emular: fue que buscar ROMs una por una, en un aparato distinto cada vez, no escala. RomM convirtió eso en un catálogo con portadas que se abre desde cualquier navegador de la casa."
---

Un servidor de retrogames no lo monté porque quisiera emular mejor que nadie. Lo monté porque mi hijo estaba de vacaciones, quería jugar, y el camino que había —buscar el ROM, bajarlo, instalarlo, probar el emulador, repetir— era una tarde entera por juego. Ese es el problema real: no la emulación, la **logística**.

## El problema, con nombre

El punto de partida era este:

```text
un niño de vacaciones, sin PC propia para jugar
juegos que le gustan: Roblox, Minecraft, Spore, emulados de
  SNES / Genesis / arcade / Game Boy, y varios de Steam
aparatitos disponibles: una laptop, una tablet, un telefono
```

Nada de eso es un problema si el juego vive en la nube. El problema aparece cuando el juego vive en un **archivo** y ese archivo tiene que llegar al aparato correcto, con el emulador correcto, sin que él tenga que saber qué es un core de RetroArch. Estuve descargando ROMs de a una para probar que funcionaran: eso no es un servicio, es una favela.

Lo que yo quería era otra cosa: **un catálogo**. Un lugar donde se vea la portada, el nombre, la plataforma y un botón. Que se abra desde el navegador que ya tiene a mano. Y que crezca con lo que a él le interese, no con la lista que yo crea que le interesa.

## El desarrollo: RomM, no un emulador suelto

La pieza que resuelve eso es **RomM** (`rommapp/romm`), un catálogo autoalojado de ROMs con portadas, sinopsis y metadatos, más un emulador en el navegador. Corre como contenedor con su propia base de datos:

```text
romm      catálogo + interfaz + servidor de ROMs
romm-db   MariaDB con el índice y los metadatos
```

La decisión de arquitectura que importa —y que conviene entender antes de pelearse con el rendimiento— es que **el servidor no emula**. RomM sirve el archivo y los metadatos; la emulación ocurre **en el cliente**, sobre **EmulatorJS**, que por debajo es RetroArch compilado a WebAssembly. Traducción práctica:

- el aparato que abre el juego pone la CPU y la GPU;
- el homelab pone el ancho de banda y el catálogo;
- por eso el telefono o la laptop lenta son los que mandan, no el servidor.

El paquete de plataformas que soporta EmulatorJS cubre lo que hacía falta, y de sobra: SNES, Genesis, arcade y MAME, Neo Geo, NES, Game Boy, GBA, NDS, N64, PS1, PSP, y un etcétera largo de Atari, Amiga, C64, PC Engine, Virtual Boy. Para los juegos de PC (Half-Life, Serious Sam) no aplica: esos no son ROM ni emulador, son Steam y Proton, y van por otro camino.

Donde sí hubo que leer la documentación fue en la **API**, porque el catálogo se puede automatizar y yo quería poder hacerlo. RomM expone API 5.x con autenticación por token y **scopes**. El detalle que me costó veinte minutos: si pides token sin `scope`, lo recibes, pero **toda** ruta contesta `403`. Hay que pedirlo con los permisos explícitos:

```text
POST /api/token         user/pass + scope=roms.read roms.write
                        platforms.read platforms.write
GET  /api/roms          listado
GET  /api/platforms     plataformas
```

## Pre-producción: qué sí y qué no

Antes de bajar un solo archivo definí tres cosas.

**Dónde vive.** El contenedor va junto al servicio que ya tiene el almacenamiento grande —la misma máquina que sirve el media— para no duplicar discos ni mover archivos por la red dos veces. Datos y base en un directorio propio del proyecto, que es lo que respaldo.

**Cómo se llama cada cosa.** Los sets buenos tienen nomenclatura **No-Intro** (para consolas) y **MAME** (para arcade). Eso no es un capricho estético: el matching de metadatos y portadas depende del nombre exacto del archivo. Un `Super Mario Bros 3 (U).nes` y un `Super Mario Bros 3 (USA).nes` no son el mismo archivo para el scraper.

**Qué plataformas entran.** Decidí por lo que él juega y por lo que un control de telefono o teclado puede disfrutar: SNES, Genesis, Neo Geo, arcade, NES, Game Boy, GBA, N64, NDS, PS1 y PSP. Lo demás queda apagado hasta que haga falta.

Y un detalle que no es obvio hasta que te falta: los **BIOS**. Varias plataformas no arrancan sin el firmware de la consola en la carpeta de BIOS. Hoy son cinco archivos, y son la diferencia entre "el emulador carga y muestra negro" y "el juego corre".

## Post-producción: cómo se sabe que quedó bien

Aquí es donde un catálogo se separa de una carpeta con archivos. Lo que verifico:

```text
heartbeat del servicio      responde y declara la version
                            (hoy 5.5.2)
biblioteca indexada         189 ROMs en 11 plataformas
BIOS                         5 archivos
peso total                  6.3 GB
```

El desglose por plataforma, que es lo que de verdad dice si el catálogo está equilibrado:

```text
snes 27   genesis 27   neogeomvs 27   arcade 22   nes 21
gb 14     n64 13       nds 11         psx 10      gba 10   psp 7
```

Y los datos que hacen que se vea como un catálogo y no como un índice: portadas y metadatos vienen de fuentes que RomM integra —**SteamGridDB** para arte, **ScreenScraper** para fichas—, y cada juego entra con su carátula, su año y su plataforma. También quedan respaldos del proyecto (base de datos y recursos) para no volver a armar la colección desde cero.

## Adaptación a la vida diaria

Esto es lo que cambió en la casa, que es lo que justifica mantener el servicio:

- **Se abre desde el navegador.** Nadie instala nada. La tablet, el telefono y la laptop ven el mismo catálogo con las mismas portadas.
- **El botón de descarga hace la logística.** Elige el juego, lo baja o lo juega ahí mismo. Se acabó el "papá, no abre".
- **Creció con lo que él pidió.** No con mi lista de clásicos ochenteros: con lo que él juega. Cuando pidió algo, se agregó y ya.
- **En la laptop juega mejor que en el navegador.** Para lo pesado (PS1, PSP, N64) instaló RetroArch y baja el mismo archivo del catálogo: el catálogo sirve, el emulador nativo rinde más.
- **Lo de PC va aparte.** Roblox, Spore y los de Steam no viven aquí; el catálogo es para lo que nace en una consola.

## Lo que aprendí

- **El servidor no emula; el cliente sí.** Si un juego se traba, el culpable es el aparato que lo abre, no el homelab. Ahorra una tarde de buscar el problema en el lugar equivocado.
- **PSP en el navegador exige HTTPS.** El núcleo de PSP necesita contexto seguro: servido por HTTPS funciona, por HTTP no. Si el catálogo ya va por el túnel con certificado, esto viene gratis.
- **Los metadatos dependen del nombre del archivo.** Antes de culpar al scraper, revisa la nomenclatura.
- **Los BIOS son requisito, no adorno.** Sin ellos la mitad de las plataformas "no funcionan" y el emulador no te dice por qué.
- **La API necesita scopes.** Un token sin scope es un token que no sirve para nada y no lo explica.

## Fuentes

- RomM, documentación oficial y repositorio `rommapp/romm` — `github.com/rommapp/romm`.
- EmulatorJS, núcleos soportados — `emulatorjs.org/docs/`.
- No-Intro, estándares de nomenclatura de ROMs — `no-intro.org`.
- Notas internas del homelab del proyecto `retrogames` (inventario, API y verificación del servicio).
