---
title: "Habilitar y deshabilitar internet explorer en Windows 10 u 11 desde cmd en modo"
date: 2022-08-29T14:28:36-06:00
draft: true
tags: ["windows"]
categories: ["guias"]
summary: "Habilitar y Deshabilitar Internet Explorer en Windows 10 u 11 desde CMD en modo administrador: Habilitar: dism…"
---
Habilitar:

```
dism /online /Add-Capability /CapabilityName:Browser.InternetExplorer~~~~0.0.11.0
```

Deshabilitar:

```
dism /online /Remove-Capability /CapabilityName:Browser.InternetExplorer~~~~0.0.11.0
```

**Nota:** Esta opción es para plataformas corporativas o gubernamentales que requieren y/o trabajan con el antiguo navegador internet explorer 11, mismo que para mayor comodidad se usa desde el nuevo Edge agregando el link al modo compatibilidad.

![Habilitar y deshabilitar internet explorer en Windows 10 u 11 desde cmd en modo](/images/telegram/photo_183@29-08-2022_14-28-36.jpg)
