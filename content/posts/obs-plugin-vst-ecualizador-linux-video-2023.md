---
title: "Ecualizador VST en OBS sobre GNU/Linux nativo (y en Flatpak)"
date: 2023-04-18T20:41:40-07:00
draft: false
tags: ["obs", "vst", "audio", "linux", "flatpak", "video"]
categories: ["video"]
summary: "Instalar un ecualizador VST nativo en OBS Studio sobre Linux, con la ruta de los plugins y el detalle del Flatpak. Acompana al video del mismo nombre (7:42)."
---

Este post acompana al video **OBS Plugin Ecualizador VST en GNU Linux Nativo** (7:42, publicado el 18 de abril de 2023). Es de los pocos videos del canal que no es de sistemas ni de iPhone: es de audio, y resuelve un problema que sigue apareciendo en cualquier instalación de OBS sobre Linux.

## Qué resuelve

```text
OBS en Linux no trae ecualizador como el de otros sistemas
y el filtro de audio que si trae no da para corregir voz
-> hace falta un plugin VST, y el plugin tiene que "aparecer"
   dentro de OBS, que es donde todos se atoran
```

El video usa un paquete de plugins libres (los LSP) y resuelve lo único que de verdad importa: **dónde tiene que estar el archivo para que OBS lo vea**.

## Los pasos

```bash
# 1) descargar y descomprimir el paquete de plugins VST para Linux

# 2) copiar los plugins a la carpeta que OBS revisa
mkdir -p $HOME/.vst
cp -R $HOME/Descargas/lsp-plugins-vst2-*/usr/lib/vst/ $HOME/.vst/
```

Y después, dentro de OBS, se agrega desde el panel de **filtros** del dispositivo de audio: se elige el plugin y aparece el ecualizador.

## El detalle del Flatpak (que es la mitad del video)

Si OBS está instalado como Flatpak, la carpeta de casa funciona distinto: el paquete está **aislado** y no ve `~/.vst` por su cuenta. Hay que abrirle la puerta desde el gestor de permisos del Flatpak, declarando la variable de entorno:

```text
VST_PATH = $HOME/.vst
```

Sin eso, los plugins están bien copiados y OBS simplemente no los lista. Es el error más común de todo el asunto.

## Notas

- **La ruta no es negociable.** OBS revisa carpetas específicas para VST; copiar los archivos "donde sea" no funciona.
- **Nativo contra Flatpak es la bifurcación del video.** En la instalación nativa, el plugin se toma solo. En Flatpak, hay que declarar la variable de entorno.
- **Y una advertencia útil:** las versiones del paquete cambian. Si la ruta del `.tar.gz` cambió, lo que importa es la carpeta `usr/lib/vst/` dentro del paquete.

## Lo que diría hoy

- **Sigue siendo el mismo problema y la misma solución**: un VST en Linux es cuestión de rutas, y en Flatpak es cuestión de permisos.
- **Los plugins de audio cambian de versión**, pero el directorio destino sigue siendo el mismo: si lo tienes bien puesto, actualizar es reemplazar archivos.

## Ver también

- [Solucionar la ejecucion de extensiones y plugins de OBS (2025)](/posts/solucion-al-problema-de-ejecucion-de-extensiones-vstobs-2025/) — la otra cara del mismo tema.
- [Corregir el error de plugins en OBS (2026)](/posts/correrir-error-de-plugins-avances-mask-de-obs-2026/) — qué hacer cuando el plugin está y OBS no arranca bien.
