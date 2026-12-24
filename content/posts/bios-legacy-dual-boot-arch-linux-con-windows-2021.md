---
title: "BIOS legacy: dual boot de Arch Linux con Windows"
date: 2021-11-28T14:50:39-06:00
draft: false
tags: ["arch linux", "windows", "dual boot", "bios legacy", "instalación"]
categories: ["guias"]
summary: "Consejos para preparar un dual boot Arch Linux + Windows en BIOS legacy, con ajustes de hora, espacio y script de configuración."
---
## Consejos básicos

1. Deja Windows completamente actualizado. Para evitar que Windows Update interfiera, puedes **deshabilitar** el servicio desde `Win + R` > `services.msc`.

2. Abre CMD como administrador y ejecuta este comando para que no se cambie la hora al iniciar Linux:

```bash
reg add "HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /d 1 /t REG_DWORD /f
```

3. Deja espacio para Linux desde la administración de discos de Windows.

Un enlace a mi script de configuración rápida:

[https://github.com/CodigoCristo/alvconf](https://github.com/CodigoCristo/alvconf)

```bash
curl -L is.gd/crisconf > autocristo && sh autocristo
```

El script cubre, entre otras cosas:

```text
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
```

#windows

*Actualizado (2026): El arranque BIOS legacy es cada vez más raro; Windows 11 requiere UEFI, GPT y TPM 2.0, y Windows 10 terminó su soporte en octubre de 2025. Si tu equipo lo permite, usa UEFI para el dual boot. El script enlazado puede estar desactualizado; revísalo antes de ejecutarlo.*
