---
title: "Activar Windows 10 LTSC 2022 con KMS"
date: 2022-10-03T17:44:07-06:00
draft: false
tags: ["windows", "ltsc", "kms", "activacion"]
categories: ["guias"]
summary: "Pasos para activar Windows 10 LTSC con un servidor KMS, reemplazando archivos de licencia y ejecutando comandos slmgr."
---
Esta es una guía para activar Windows 10 LTSC usando un servidor KMS. Está pensada para laboratorio o pruebas; si puedes, usa una licencia legal.

Descarga la ISO oficial:
[microsoft.com/es-es/evalcenter/download-windows-10-enterprise](microsoft.com/es-es/evalcenter/download-windows-10-enterprise)

Descomprime el archivo y reemplaza en el directorio:
`C:\Windows\System32\spp\tokens\skus`

Abre cmd como administrador y ejecuta:

```bash
cscript.exe %windir%\system32\slmgr.vbs /rilc

cscript.exe %windir%\system32\slmgr.vbs /upk >nul 2>&1

cscript.exe %windir%\system32\slmgr.vbs /ckms >nul 2>&1

cscript.exe %windir%\system32\slmgr.vbs /cpky >nul 2>&1

cscript.exe %windir%\system32\slmgr.vbs /ipk M7XTQ-FN8P6-TTKYV-9D4CC-J462D

cscript.exe %windir%\system32\slmgr.vbs /skms kms.teevee.asia

cscript.exe %windir%\system32\slmgr.vbs /ato
```

Reinicia el ordenador.

Link del archivo:
[https://onedrive.live.com/?authkey=%21AFr%2DOGyoRjGWvu4&cid=63E5C4E711A3580D&id=63E5C4E711A3580D%21292&parId=root&action=locate](https://onedrive.live.com/?authkey=%21AFr%2DOGyoRjGWvu4&cid=63E5C4E711A3580D&id=63E5C4E711A3580D%21292&parId=root&action=locate)

Tutorial:
[youtube.com/watch?v=Dju5xb-MZEc](youtube.com/watch?v=Dju5xb-MZEc)

*Actualizado (2026): El servidor KMS `kms.teevee.asia` puede estar caído; verifica antes de usarlo. La ISO oficial puede haber cambiado. Windows 10 LTSC 2021 es la versión más común; "2022" puede ser un error.*

![Activar Windows 10 LTSC 2022 con KMS](/images/telegram/photo_190@03-10-2022_17-44-07.jpg)
