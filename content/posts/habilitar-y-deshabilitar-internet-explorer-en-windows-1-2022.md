---
title: "Habilitar y deshabilitar Internet Explorer en Windows 10 u 11 desde CMD"
date: 2022-08-29T14:28:36-06:00
draft: false
tags: ["windows", "internet-explorer", "cmd", "dism"]
categories: ["guias"]
summary: "Comandos DISM para habilitar o deshabilitar Internet Explorer 11 en Windows 10/11 desde cmd como administrador, con nota sobre su retiro."
---
Internet Explorer 11 ya está retirado, pero en algunas instalaciones corporativas o gubernamentales todavía se necesita. Estos comandos DISM permiten habilitarlo o deshabilitarlo desde cmd como administrador.

## Habilitar

```bash
dism /online /Add-Capability /CapabilityName:Browser.InternetExplorer~~~~0.0.11.0
```

## Deshabilitar

```bash
dism /online /Remove-Capability /CapabilityName:Browser.InternetExplorer~~~~0.0.11.0
```

**Nota:** Esta opción es para plataformas corporativas o gubernamentales que requieren y/o trabajan con el antiguo navegador Internet Explorer 11. Para mayor comodidad, se puede usar desde el nuevo Edge agregando el enlace al modo compatibilidad.

*Actualizado (2026): IE11 está retirado y Microsoft recomienda usar el modo IE de Edge. Los comandos DISM pueden seguir existiendo en algunas versiones de Windows 10/11, pero han ido desapareciendo.*

![Habilitar y deshabilitar Internet Explorer en Windows 10 u 11 desde CMD](/images/telegram/photo_183@29-08-2022_14-28-36.jpg)
