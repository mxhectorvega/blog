---
title: "iCloud bypass en iOS 13.3.x desde Windows: lo que documentaba el video"
date: 2020-02-02T15:49:02-08:00
draft: false
tags: ["ios", "icloud", "windows", "video"]
categories: ["video"]
summary: "La documentacion del procedimiento de 2020 para iOS 13.3.x desde Windows: recomendaciones, requisitos y el orden de los pasos, tal como se publicaron. Acompana al video del mismo nombre (10:40)."
---

Este post acompana al video **TUTORIAL ICLOUD BYPASS IOS 13.3.X EN WINDOWS** (10:40, publicado el 2 de febrero de 2020). Lo escribo como **documentación de lo que el video cubría**, no como un procedimiento para seguir hoy: es material de 2020, de una versión de iOS que ya no existe.

## Qué era el problema

Entre el jailbreak y el "bypass" hay una diferencia que en 2020 se confundía mucho: el jailbreak te da control del sistema; el bypass buscaba **saltar la pantalla de activación** en dispositivos bloqueados. El video mezcla las dos cosas porque en esa época se usaban los mismos exploits (el `checkm8`) para ambas.

## Lo que documentaba el video

Las recomendaciones que publiqué en la descripción, en su orden original:

```text
1. Descomprimir el archivo del bypass en C:/ o D:/ (no en rutas profundas)
2. Restaurar el iPhone en modo recovery con su archivo .ipsw desde iTunes
3. Instalar .Net Framework
4. Instalar iTunes
5. Desactivar antivirus y firewall
6. Ejecutar con doble clic (no con "ejecutar como administrador")
7. Si se queda en la pantalla de bloqueo: usar la herramienta opcional
8. Si no responde: gestos de iPhone X, o repetir el procedimiento
```

## Por qué estas notas importan (aunque el procedimiento no)

- **Las recomendaciones 5 y 6 son el retrato de la época.** Desactivar el antivirus y ejecutar "sin permisos de administrador" dicen mucho del tipo de software con el que se trabajaba: herramientas cerradas, sin firma, que el propio sistema intentaba bloquear.
- **La recomendación 2 es la que revela el orden real.** Restaurar el dispositivo **antes** de cualquier otra cosa era requisito, no sugerencia.
- **La recomendación 1 es una lección general que sigue valiendo:** el software de bajo nivel funciona mal en rutas con espacios y acentos. Sacarlo a la raíz del disco es viejo consejo de técnico.

## Lo que diría hoy

- **Esto es histórico.** iOS 13.3 dejó de existir hace años, los exploits de esa generación están parchados, y las herramientas de 2020 no corren en un sistema actual.
- **Y hay que decirlo claro:** un bypass de activación sobre un dispositivo que no es tuyo es otra cosa. Esta entrada documenta lo que el video hacía y con qué requisitos, no invita a repetirlo.
- **Lo que sí se puede rescatar como técnica:** entender que los procedimientos de bajo nivel dependen de versiones exactas —de sistema, de firmware y de herramienta— y que cuando una de las tres cambia, el procedimiento entero se cae.

## Ver también

- [RA1NUSB: Checkra1n desde un USB, en cualquier PC](/posts/tutorial-ra1nusb-jailbreak-ios-video-2020/) — el método con USB que este video usaba como base.
- [iCloud bypass en iOS 13.4.x con RA1NUSB: lo que documentaba el video](/posts/icloud-bypass-ios-134-ra1nusb-video-2020/) — la continuación para la versión siguiente.
