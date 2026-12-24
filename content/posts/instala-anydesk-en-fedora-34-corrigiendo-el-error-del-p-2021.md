---
title: "Instala AnyDesk en Fedora corrigiendo el error de libpangox"
date: 2021-05-03T06:22:40-06:00
draft: false
tags: ["fedora", "anydesk", "dnf", "linux"]
categories: ["guias"]
summary: "Cómo resolver el error de dependencia libpangox-1.0.so.0 al instalar AnyDesk en Fedora usando pangox-compat de un repo antiguo."
---
## El error

Al intentar instalar AnyDesk, DNF me devolvió esto:

```
Requires: libpangox-1.0.so.0
You could try using --skip-broken to work around the problem
```

## La solución

El paquete `pangox-compat` ya no está en los repos actuales, así que lo saqué del repositorio de Fedora 32:

```bash
sudo dnf --releasever=32 install pangox-compat.x86_64
```

Y después instalé AnyDesk con normalidad:

```bash
sudo dnf install https://download.anydesk.com/linux/anydesk_6.1.1-1_x86_64.rpm
```

**Nota:** esto es para distros con DNF. Si usas Silverblue, puedes instalarlo desde Flatpak.

*Actualizado (2026): las versiones recientes de AnyDesk ya no piden `libpangox`, así que lo primero es probar con la versión actual desde la web oficial de AnyDesk. El truco de `pangox-compat` solo hace falta si sigues viendo el error, y ojo: el repo de Fedora 32 puede ya no estar disponible.*

![Instala AnyDesk en Fedora corrigiendo el error de libpangox](/images/telegram/photo_56@03-05-2021_06-22-40.jpg)
