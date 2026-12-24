---
title: "Activar temas en Windows 21H1 DrLite 2.8"
date: 2021-06-09T14:24:15-06:00
draft: false
tags: ["windows", "temas", "personalizacion", "ultrauxthemepatcher"]
categories: ["guias"]
summary: "Pasos para habilitar temas personalizados: activar el servicio Temas, parchear los DLL del sistema y copiar los archivos de tema."
---
Pasos para habilitar temas personalizados en esta build:

1. Pulsa **Windows + R**.
2. Escribe `services.msc` y acepta.
3. Busca el servicio **Temas**.
4. Haz doble clic sobre él.
5. Cambia el tipo de inicio de *Manual* a *Automático*.
6. Parchea los DLL del sistema con **UltraUXThemePatcher**.
7. Copia los temas y pégalos en `C:\Windows\Resources\`.
8. Selecciona el tema desde Personalizar, como siempre.

**Nota:** los temas los puedes descargar de muchas webs, incluida DeviantArt.

*Actualizado (2026): Windows 21H1 ya no recibe soporte; en las versiones actuales de Windows 10/11 usa la versión más reciente de UltraUXThemePatcher (la 3.7.2 quedó obsoleta) y verifica que sea compatible con tu build antes de parchear.*
