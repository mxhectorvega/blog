---
title: "Activar office lts profesional plus 2021"
date: 2022-05-11T11:11:58-06:00
draft: true
tags: ["audio", "windows"]
categories: ["guias"]
summary: "ACTIVAR OFFICE LTS PROFESIONAL PLUS 2021 1. Abrir CMD como administrador Tecla windows, abrir cmd como…"
---
1. Abrir CMD como administrador
Tecla windows, abrir cmd como administrador.

2. Ir al directorio de instalación del Office 2021 (según arquitectura):

```
cd /d %ProgramFiles(x86)%\Microsoft Office\Office16

cd /d %ProgramFiles%\Microsoft Office\Office16

3. Ejecutar desde CDM la siguientes líneas:
for /f %x in ('dir /b ..\root\Licenses16\ProPlus2021VL_KMS*.xrm-ms') do cscript ospp.vbs /inslic:"..\root\Licenses16\%x"

cscript ospp.vbs /setprt:1688

cscript ospp.vbs /unpkey:6F7TH >nul

cscript ospp.vbs /inpkey:FXYTK-NJJ8C-GB6DW-3DYQT-6F7TH

cscript ospp.vbs /sethst:s8.uk.to

cscript ospp.vbs /act
```

**NOTA:** "Office LTS Profesional Plus 2021" se sugiere descargarlo con la herramienta Office Tool Plus descargada desde la web [https://otp.landian.vip](https://otp.landian.vip)

![Activar office lts profesional plus 2021](/images/telegram/photo_153@11-05-2022_11-11-58.jpg)
