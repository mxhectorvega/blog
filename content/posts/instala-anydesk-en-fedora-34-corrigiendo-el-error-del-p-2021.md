---
title: "Instala AnyDesk en Fedora 34 corrigiendo el error del paquete faltante libpangox-1.0.so.0"
date: 2021-05-03T06:22:40-06:00
draft: true
tags: ["fedora"]
categories: ["guias"]
summary: "INSTALA ANYDESK EN FEDORA 34 CORRIGIENDO EL ERROR DEL PAQUETE FALTANTE LIBPANGOX-1.0.SO.0 ● Mensaje de error al…"
---
● Mensaje de error al intentar instalar AnyDesk:

```
Requires: libpangox-1.0.so.0
You could try using --skip-broken to work around the problem
```

● Primero, instale el paquete pangox-compat desde el repositorio de lanzamiento de *fedora 32*:

```
sudo dnf --releasever=32  install pangox-compat.x86_64
```

● Luego instale anydesk normalmente:

```
sudo dnf install https://download.anydesk.com/linux/anydesk_6.1.1-1_x86_64.rpm
```

**NOTA:** Este procedimiento es claramente para SO con el gestor de paquetes DNF y en caso de querer instalarlo en la rama SIlverBlue, lo puede hacer desde Flatpak

![Instala AnyDesk en Fedora 34 corrigiendo el error del paquete faltante libpangox-1.0.so.0](/images/telegram/photo_56@03-05-2021_06-22-40.jpg)
