---
title: "SIMMOP: el reporte de puerto que antes armaba a mano"
date: 2026-12-25T00:32:00-06:00
draft: false
tags: ["simmop", "meteorologia", "scraping", "api", "docker", "homelab", "veracruz"]
categories: ["homelab"]
summary: "El reporte de puerto se armaba leyendo tres sitios que pintan todo por JavaScript. De ese problema salio SIMMOP: un colector que pega directo a las APIs, consolida fuentes y publica el tablero."
---

Hay servicios que montas porque te gustan y otros porque te **estorban**. SIMMOP es del segundo tipo: nació de un reporte que se armaba a mano todas las mañanas, leyendo datos de tres sitios distintos que pintan todo por JavaScript, comparando cifras que no coinciden y redactando el mensaje al final. Eso, todos los días, no escala — y encima deja la puerta abierta a que la prisa meta un número equivocado.

## El problema, con nombre

El reporte de las 06:00 del puerto pide, cuando menos, esto:

```text
cielo, viento y direccion, velocidad, rachas
oleaje, temperatura, presion barometrica, humedad, visibilidad
estado operativo de navegacion (abierto / cerrado, por bahia)
```

Parece trivial hasta que ves de dónde sale cada dato:

- el sitio de mareas **no trae los valores en el HTML**: los pinta JavaScript, así que copiar y pegar te da guiones;
- el tablero oficial del puerto publica el estado de navegación por llamadas internas, no en texto plano;
- las **estaciones en vivo** de la red nacional van en otro portal, con horarios de transmisión distintos;
- y el **oleaje** —lo más delicado de todo— viene de otra familia de datos, porque cerca del puerto no hay medición de olas.

Tres o cuatro fuentes, tres formatos, dos zonas horarias. El problema no era obtener un dato: era **consolidarlos sin equivocarse**.

## El desarrollo: pegarle a la API, no al navegador

La primera decisión, y la que ahorró más trabajo, fue entender que no había que **raspar la página**. Los valores no están en el DOM: están detrás. Lo que hice fue leer los parámetros que el propio sitio usa y pedirle el JSON directo a su backend —el que alimenta ese mismo tablero—, que devuelve hora por hora y día por día. Diez minutos leyendo el JavaScript de la página ahorran semanas de pelear con un navegador automatizado.

Con eso, el resto del pipeline:

```text
1 ingesta    cada pocos minutos, todas las fuentes en paralelo
2 consolidacion   un valor por concepto, con la media de las
                  que miden lo mismo + la antiguedad de cada una
3 API        /api/estado.json  (el dato crudo y el promedio)
4 publicacion     tablero web + consumo del panel de la casa
```

El detalle que separa un juguete de una herramienta: **consolidar no es promediar todo**. Las estaciones de la zona discrepan entre ellas en dirección y en velocidad (es normal: miden puntos físicos distintos, uno en el arrecife y otro en tierra, a kilómetros). Y el oleaje de la dársena se lee de un **modelo**, no de un sensor, porque ese sensor cerca del puerto no existe o está fuera de servicio. Así que el tablero muestra el dato, dice de dónde salió, y **no funde medición con modelo** como si fueran lo mismo.

## Pre-producción: unidades, jerarquía y basura

Antes de publicar nada, tres cosas que se deciden una vez y ya:

**Las unidades, con norma.** Viento y rachas en km/h con su equivalencia, y el nudo escrito **`kn`** —con respaldo en ISO 80000-3 y el folleto del SI del BIPM, que lo recomienda por sobre `kt`, que además se confunde con kilotonelada. Oleaje en metros con su equivalente en pies. Suena pedante hasta que dos personas leen el mismo tablero y sacan números distintos.

**Qué manda y qué no.** La medición manda para decidir; el modelo sirve para lo que viene. Cuando una lectura parece rara, la pregunta correcta no es "¿cuál está mal?", sino "¿estamos comparando el mismo punto y el mismo instrumento?".

**El rango físico.** Aquí me salvé de un error silencioso: un proveedor puede entregar **un 0 entre valores buenos** (visto: presión en cero, en medio de lecturas correctas). Ese cero entra a la media y la arruina. El colector descarta todo lo que caiga fuera de rango físico —presión 900–1100 hPa, humedad 0–100 %, dirección 0–360°, etc.— y lo deja registrado, en vez de esconderlo.

## Post-producción: cómo se comprueba que el tablero no miente

- **El estado de navegación se cita, no se infiere.** Sale del tablero oficial con su fecha y su hora de último cambio. El oleaje no decide si el puerto abre: eso lo decide la autoridad, y el sistema lo reproduce.
- **Cada estado lleva su antigüedad.** "hace 4 h" al lado del estado, porque un cierre de hace dos días se lee igual que uno vigente si no lo pones.
- **Sensor caído ≠ calma.** Valores en cero con rótulo de mantenimiento son instrumento muerto, no ausencia de viento. El sistema revisa la fecha de lectura antes de publicar ese dato.
- **El registro de ingesta.** Cada fuente deja rastro de cuándo llegó y con qué calidad, así que cuando un número no cuadra hay a dónde ir a mirar.

## Adaptación a la vida diaria

- **El reporte de la mañana sale de ahí.** Los datos llegan consolidados y el mensaje se arma con ellos, en vez de leer tres sitios a mano.
- **El tablero se consulta solo.** Un solo lugar donde ver el estado, las condiciones y la previsión de las próximas horas.
- **El panel de la casa bebe de la MISMA fuente.** El widget de clima del panel no es una segunda vía al clima: consume el mismo JSON del sistema. Si SIMMOP corrige un campo, el panel cambia con él — nunca hay dos verdades.
- **La identidad importa.** El tablero lleva el nombre completo del sistema, su sigla y el escudo institucional de favicon, para que un PDF o un correo que salga de ahí se identifique solo. Un ancla o una brújula de favicon es genérico y no sirve.

## Lo que aprendí

- **Si la página pinta por JavaScript, no raspes el DOM: ve por la API.** Es más rápido, más estable y no se rompe cuando cambian el diseño.
- **Medición y modelo no se promedian juntos.** Se reporta cada uno con su etiqueta.
- **Un cero en una serie de datos buenos es veneno estadístico.** El filtro por rango físico no es opcional.
- **La antigüedad de un dato es parte del dato.** Sin ella, un valor de ayer parece de hoy.
- **El símbolo correcto no es un detalle.** `kn` y no `kt`, con norma que lo respalde.
- **Separar responsabilidades:** ingesta, consolidación, API y presentación en capas distintas. Cuando algo falla, sabes dónde buscar.

## Fuentes

- API de datos marinos de Náutide (backend de tablademareas) — consulta `wcache`.
- SMN, **SIVEA**: estaciones en tiempo real de la red nacional.
- Tablero operativo oficial del puerto (mediport / ASIPONA) para el estado de navegación.
- Windy, modelo ECMWF **WAM** para oleaje (modelo, no medición).
- ISO **80000-3** y folleto del SI del **BIPM** (Tabla 8) para el símbolo `kn`.
- Notas internas del homelab del proyecto `simmop` (colector, consolidación y verificación).
