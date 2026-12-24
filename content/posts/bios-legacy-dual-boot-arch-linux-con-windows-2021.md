---
title: "BIOS legacy - dual boot - Arch Linux con Windows"
date: 2021-11-28T14:50:39-06:00
draft: true
tags: ["arch", "x11", "windows", "git"]
categories: ["guias"]
summary: "BIOS LEGACY - Dual boot - Arch lInux con Windows Consejos básicos: 1. Su sistema Windows debe tener todas las…"
---
Consejos básicos:**

1. Su sistema Windows debe tener todas las actualizaciones
para **deshabilitar** el servicio de windows update ejecutando 
Win + R > 

```
services.msc
```

2. Abrir CMD como administrador y ejecutar para que no se cambie la hora al iniciar linux: 
`reg add "HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /d 1 /t REG_DWORD /f`

3. Dejar espacio para linux desde windows disk

Un enlace para mi script rápida configuración:
[https://github.com/CodigoCristo/alvconf](https://github.com/CodigoCristo/alvconf)

```
curl -L is.gd/crisconf > autocristo && sh autocristo
```

 

#######################
# 1. Crea hostname
# 2. Crea Usuario
# 3. Clave de root
# 4. Pais
# 5. Idioma
# 6. Carpetas de usuario
# 7. Zona horaria
# 8. Instala Xorg
# 9. Teclado en Xorg
# 10. Actualiza mirrorlist
#######################

#windows
