---
title: "Minecraft Bedrock desde internet con CGNAT (y sin que nadie instale nada)"
date: 2026-12-25T00:55:00-06:00
draft: false
tags: ["minecraft", "bedrock", "cgnat", "cloudflare", "udp", "homelab"]
categories: ["homelab"]
summary: "El plan tiene CGNAT: no hay puertos que abrir. Y los jugadores no van a instalar software. El hallazgo fue que Bedrock moderno ya no es solo UDP: su senalizacion es HTTP plano y el tunel que ya tenia si la podia llevar."
---

Este es el post que más veces empezó con un "no se puede". El servidor de Minecraft Bedrock tenía que ser **público** —para que entren los amigos de mi hijo desde su casa, con su app y nada más— y mi línea es **CGNAT**: el proveedor te mete detrás de su propio NAT y no hay puertos que abrir, porque no hay una IP pública tuya. Además había un requisito que mataba la mitad de las soluciones: **prohibido que el jugador instale software**. Nada de VPN, nada de clientes, nada de "pásame un link".

## El problema, con nombre

```text
servidor Bedrock en casa (el de los ninos)
entrar desde internet -> imposible: CGNAT, sin puertos
el jugador NO instala nada (solo su app de Minecraft)
y encima, el juego no es un solo puerto UDP: son varios
puertos por jugador, porque cada uno abre su propia pata
```

Ese último renglón es el que casi todos pasan por alto: Bedrock histórico era "UDP 19132 y ya"; desde las versiones modernas el transporte cambió y aparece un puerto UDP **por jugador**. Abrir "un puerto" deja de ser la solución aunque pudieras abrirlo.

## El desarrollo: leer el protocolo antes de pelear con la red

Antes de comprar nada, medí lo que muchos dan por hecho. Y el hallazgo cambió todo el diseño:

```text
TCP server-port (19132)  handshake / senalizacion  -> ES HTTP
                         (responde a GET /v1/join)
UDP (1 por jugador)      gameplay WebRTC/ICE, se anuncia aparte
```

**La señalización es un simple HTTP.** Y yo ya tenía un túnel que habla HTTP. Traducción: la parte que *presenta* al servidor podía salir por el túnel que ya usaba para el resto del homelab, sin abrir nada. Nadie lo había intentado porque las herramientas comerciales asumen que necesitas su plan de pago, y el tipo de túnel que prometían murió cuando Mojang cambió el transporte.

Con eso, la arquitectura quedó de dos patas, cada una con la herramienta que sí le corresponde:

```text
senalizacion  HTTP   -> tunel existente -> servidor
gameplay      UDP    -> relay gratis (anycast), anunciado por el server
```

Y el detalle fino que hace que todo funcione **también dentro de la casa**: para el jugador en la red local, la señalización va directa y el **UDP también** —el servidor anuncia su dirección local y el cliente la prefiere. Verificado con capturas de tráfico: cliente en casa ↔ servidor, directo, sin relay. Los de fuera entran por el relay; los de casa van a velocidad de LAN.

## Pre-producción: la dirección única y los ajustes que nadie documenta

**Un solo nombre y un solo puerto, dentro y fuera:**

```text
mc.<mi-dominio>:80     lo comparten los ninos y funciona en cualquier red
```

Para que eso funcione hicieron falta dos piezas:

- **Que el nombre resuelva distinto según de dónde vengas.** En internet resuelve al túnel; en la LAN, un rewrite del DNS de la casa lo manda al servidor directo. Un nombre, dos rutas.
- **Un ajuste de zona que se ve tonto y no lo es:** el proxy HTTPS respondía `301` a http, y el cliente de Bedrock habla **HTTP plano y no sigue redirecciones**. Hubo que apagar el forzado de https en la zona. Se probaron dos rutas oficiales alternativas antes (reglas de página y reglas de configuración) y ninguna aceptaba el ajuste; la única que lo aplicó fue la del ajuste de zona.

**Y las dos llaves que, si faltan, rompen el UDP.** El servidor tiene que **anunciar** su dirección **pública**; si anuncia la privada, la señalización pasa pero el jugador muere en la pata UDP con un error de conexión inicial. Son dos líneas en la configuración del servidor, y sin ellas el diagnóstico se vuelve loco porque "conecta pero no entra al mundo".

## Post-producción: la verificación que cierra el caso

La prueba que vale no es un ping: es un jugador real en otra red.

```text
senalizacion por el tunel       200 + JSON
senalizacion simulando la LAN   200 + JSON
servidor escuchando TCP y UDP   contadores a 1 y 1
jugador conectado               campo "players" de la API
RUTA REAL DEL GAMEPLAY          tcpdump: en casa directo,
                                de fuera por el relay
PRUEBA FINAL                    celular con datos moviles, wifi de
                                casa apagado -> entro al mundo
```

Esa última línea es la que se prueba, no la que se supone. Y de la medición salió el dato que esperaba: el relay gratuito mete unos **136 ms** de ping (el anycast te manda lejos), jugable sin drama; en la casa es directo.

También hubo limpieza, que es parte del trabajo: se retiraron las reglas de redirección de puertos que ya eran **inútiles bajo CGNAT**, un nombre viejo que apuntaba a la IP del proveedor, y un servicio de DNS dinámico que estaba corriendo con **cero cuentas** (actualizando nada). Un homelab se mantiene también quitando lo que ya no tiene sentido.

## Adaptación a la vida diaria

- **Los niños escriben una dirección y entran.** La misma dentro y fuera de la casa. Sin configuración, sin "espera, ábrete el puerto".
- **El panel del servidor está en la web** (con su interfaz de administración), y ahí se ve el estado del mundo.
- **Los de fuera no notan nada.** El ping del relay es de juego: entran, juegan y salen.
- **Regla doméstica aprendida a golpes:** nunca matar el proceso del servidor a mano. Los mundos son una base de datos embebida y un cierre sucio los puede dañar. Se apaga **el gestor**, que cierra el servidor limpiamente, y las copias del mundo se hacen **antes** de tocar nada (el respaldo automático al arrancar venía apagado).

## Lo que aprendí

- **Lee el protocolo antes de pelear con la red.** El "no se puede" era falso: el transporte moderno cambió y con él, la solución.
- **La limitación de una herramienta no es la de tu problema.** Que una herramienta comercial cobre por cerrar UDP no significa que UDP sea imposible: significa que ese camino es el que cobran.
- **Un nombre puede tener dos rutas.** LAN directa, internet por túnel. Es más limpio que dos direcciones distintas y un instructivo.
- **Los errores de "conecta pero no entra" son de anuncio, no de red.** Si el servidor anuncia la dirección equivocada, todo lo demás está bien y el jugador no entra.
- **El cliente no sigue redirecciones.** Un `301` para él es un muro: HTTP es HTTP.
- **Los mundos se tratan como bases de datos.** Apagado limpio y respaldo antes. Nunca "kill y rezar".
- **Borra lo que quedó muerto.** Reglas de puertos que ya no aplican y servicios corriendo sin cuentas son deuda técnica que alguien va a leer como si funcionara.

## Fuentes

- Documentación oficial de playit para el túnel de Bedrock con el transporte moderno (señalización HTTP + UDP por jugador).
- Documentación del servidor Bedrock dedicado (transporte, `server-port`, `server-public-ip`, `server-udp-ports`), incluida en el propio servidor.
- Notas internas del homelab: el runbook del caso (marco completo: arquitectura, ajustes de zona, verificación y reversión).
