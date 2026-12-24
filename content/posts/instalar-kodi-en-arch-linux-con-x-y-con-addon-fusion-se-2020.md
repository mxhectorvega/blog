---
title: "Instalar Kodi en Arch Linux con el addon Fusion para series y películas"
date: 2020-10-04T23:57:44-06:00
draft: false
tags: ["arch linux", "kodi", "multimedia", "addons"]
categories: ["guias"]
summary: "Guía paso a paso para instalar Kodi en Arch y dejarlo con el addon Fusion: repositorio, zip del asistente y limpieza previa. Todo el contenido es streaming, nada offline."
---
Kodi es de esos programas que instalas una vez y ya no sueltas. Esta es la ruta que seguí para dejarlo funcionando en Arch con el addon Fusion.

## Instalar Kodi

```bash
sudo pacman -S kodi-x11
```

## Habilitar contenido no confiable

En los ajustes de Kodi hay que activar el soporte para contenido no confiable (orígenes desconocidos). Sin eso no te deja instalar nada que venga de fuera del repositorio oficial.

## Agregar el repositorio de Fusion

Dentro de Kodi, en el gestor de archivos, agrega esta fuente:

```
http://repositorio.fusionorg.net/
```

## Instalar el addon

Desde el gestor de addons, entra a la ruta del zip:

```
/Wizard Fusion Org/plugin.program.fusion.zip
```

## Ejecutar el asistente

El addon se lanza solo y te va a pedir que elijas:

```
Limpiar e instalar
```

Espera a que termine y reinicia Kodi cuando acabe.

## Listo

A disfrutar. Ojo: todo el contenido es streaming, nada queda en disco.

**Aviso:** el repositorio de Fusion ya no existe, el proyecto se discontinuó hace años, así que hoy esa URL no te va a servir. Dejo la guía como referencia histórica.
