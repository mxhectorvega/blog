---
title: "El DNS de la casa: por qué el puerto 53 del proveedor dejó de mandar"
date: 2026-12-25T00:53:00-06:00
draft: false
tags: ["dns", "adguard", "unbound", "dot", "redes", "homelab"]
categories: ["homelab"]
summary: "El proveedor devolvia NXDOMAIN en dominios legitimos por la via del :53, y la publicidad se colaba en todos los aparatos. Estas son las dos capas que puse, por que el filtro va cifrado y las trampas que costaron."
---

De todos los servicios del homelab, el DNS es el que más se nota y el que menos se ve. Cuando funciona, nadie le da las gracias. Y el día que descubrí lo que hacía el proveedor con el puerto 53, se me quitaron las ganas de agradecerle a nadie.

## El problema, con nombre

Empezó con dos síntomas que parecían cosas distintas:

```text
1  dominios legitimos que devolvian NXDOMAIN (no existe)
   solo por la via normal del DNS, por puerto 53
2  publicidad colandose en TODOS los aparatos de la casa:
   tele, telefonos, tablet, hasta el refrigerador del wifi
   con anuncios
```

El segundo es molesto. El primero es peligroso, porque un `NXDOMAIN` en un dominio bueno te deja sin servicio sin explicación. Y ninguno de los dos es controlable desde el aparato: la casa entera estaba resolviendo contra el DNS de un tercero.

## El desarrollo: dos capas, no una

Aquí es donde mucha gente se equivoca comprando la receta corta. "Pon AdGuard" no es la solución completa, porque una sola capa con un *upstream* público sigue dependiendo de la misma infraestructura que te fallaba. El stack que puse tiene dos:

```text
capa 1   filtro y cache   decide que se bloquea y que se responde
                          desde cache (rapido, con listas de bloqueo)
capa 2   resolutor        por debajo, resuelve de verdad
                          (validacion DNSSEC, sin reenviar a ciegas)
```

Y **la clave está en cómo sale la capa 1 hacia el mundo**. La primera prueba fue la respuesta ortodoxa: resolver desde la raíz (ser tu propio resolutor, sin depender de nadie). Sonó bien hasta que medí:

```text
dig @<root-server> . NS +norecurse     ->  TIMEOUT
```

**La línea del proveedor filtra UDP/53 hacia los servidores raíz.** Consecuencia importante: la recursión desde la raíz no era universal en mi caso, y un resolutor configurado así quedaba "activo" pero en fallo para todo. No se podía quitar el *upstream* público del diseño.

Entonces cambió la pregunta: no "cómo evito el upstream" sino "**cómo lo hago inaudito**". La respuesta es DNS cifrado:

```text
upstream    tls://1.1.1.1  +  tls://8.8.8.8     (DNS-over-TLS)
fallback    resolvers planos, de otro proveedor  (red de seguridad)
```

Con eso, el mismo servidor público que antes devolvía `NXDOMAIN` por el puerto 53 respondía **la IP real** por TLS. El filtro del proveedor aplicaba a consultas en claro dirigidas a resolvers conocidos; el cifrado lo esquivaba. La prueba, capturando tráfico mientras resolvía: la respuesta tenía que venir del destino esperado por el puerto cifrado, no del `:53`.

## Pre-producción: listas, memoria y candados

**Las listas, una por una.** Medir antes de apilar: el proceso pasó de **74 MB** en reposo a **654 MB** al cargar una lista grande (millones de reglas) encima de otras dos. En un contenedor de 2 GB cabe, pero el tamaño del contenedor se decide por las listas que vas a cargar, no al revés. Y se agregan de a una, para poder atribuir la regresión. Hoy: **10 listas y 96 reglas propias**.

**El resolutor, solo para la LAN.** La lista de clientes permitidos queda con el rango de la red interna: así, incluso si algún día un puerto se abre por error, desde internet no contesta.

**El límite de velocidad, con su trampa.** El límite de consultas por segundo es **por subred**, no por cliente. Con un límite bajo y una máscara amplia, todos los aparatos comparten un mismo fondo y el sobrante se descarta **en silencio**: sin error, sin rechazo, el cliente simplemente se queda esperando. Hoy quedó en 50.

## Post-producción: cómo se comprueba

- **Que valide, no que diga que valida.** Un dominio con firma DNSSEC devuelve su firma; uno con la cadena rota responde `SERVFAIL`. Si el segundo contestara normal, la validación sería decorativa.
- **Que el filtro sea de verdad.** Desde un cliente de la LAN, un dominio de anuncios debe devolver una dirección nula; y los servicios que dependen de internet (metadatos del servidor de medios, APIs) deben seguir resolviendo. Un filtro que bloquea de más es tan malo como uno que no bloquea.
- **Los números de hoy, medidos:** **293,254 consultas en 24 h, 10,329 bloqueadas (3.5 %), 29 clientes**. Ese 3.5 % es publicidad y rastreo que antes entraba a la casa.
- **La atribución, en vivo.** Cuando algo raro pasa, se mira qué cliente preguntó qué y a qué se reenvió. Ese campo —el de *a dónde salió*— es la única prueba de qué camino tomó la consulta.

## Adaptación a la vida diaria

- **Se dejó de ver publicidad en donde no hay bloqueador.** Tele, telefonos, aparatos — sin instalar nada en cada uno.
- **Un lugar para cambiarlo todo.** Cuando alguien abre un dominio que hacía falta, se agrega como excepción y aplica a toda la casa de golpe.
- **La flota de contenedores también pasa por el filtro.** Y aquí una trampa de las buenas: el motor de contenedores impone sus propios resolvers a todos los contenedores, así que los que no declaran DNS propio **se saltaban el filtro** sin que nadie se enterara. Se corrigió en **un solo lugar** (la configuración del motor) en vez de contenedor por contenedor.
- **El DHCP reparte el resolutor.** Quien se conecta a la red, resuelve contra la casa, sin configurar nada.
- **Y el respaldo va en dos sitios.** El DNS se reparte por DHCP y el filtro se configura en un punto; cuando el resolver se cae, la casa no se queda sin internet si el aparato tiene un segundo resolver de verdad (de otro proveedor, no el mismo dos veces).

## Lo que aprendí

- **El `:53` en claro no es confiable, y no siempre es tu culpa.** Si el proveedor devuelve `NXDOMAIN` en dominios buenos, el fix no es "cambiar de resolutor": es **cifrar el DNS en cada capa**.
- **Recursión desde la raíz no es un derecho.** Compruébala con una consulta sin recursión a un servidor raíz antes de diseñar la arquitectura sobre ella.
- **Un bloqueo es una respuesta, no un silencio.** El respaldo no salva un dominio bloqueado: es una respuesta válida y el sistema operativo no salta al segundo resolver. Si un servicio no puede caer, va en excepciones — no en la esperanza de que "falle y lo intente con el otro".
- **El límite de velocidad se disfraza de "el internet se traba a veces".** Un resolver que responde en menos de un milisegundo pero pierde un 5 % bajo ráfaga es el límite por subred, no pérdida de paquetes.
- **El filtro de la casa no llega solo a los contenedores.** Revísalo: hay una capa intermedia que puede estar mandándolos directo a internet.
- **Mide la memoria antes y después de cada lista.** Una lista no pesa lo mismo que tres, y una sola puede multiplicar el consumo por nueve.

## Fuentes

- AdGuard Home, documentación oficial (upstreams, DNS cifrado, límite de velocidad, listas) — `adguard.com` / `github.com/AdguardTeam/AdGuardHome`.
- Unbound, documentación oficial (validación DNSSEC, caché y `unbound-control`).
- RFC **7858**, Specification for DNS over Transport Layer Security (DoT).
- Notas internas del homelab: montaje del stack, prueba de recursión desde raíz y verificación del filtro.
