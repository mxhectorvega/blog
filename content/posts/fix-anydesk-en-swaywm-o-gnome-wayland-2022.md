---
title: "Hacer funcionar AnyDesk en Sway o GNOME con Wayland"
date: 2022-01-07T01:29:31-06:00
draft: false
tags: ["anydesk", "sway", "gnome", "wayland", "linux"]
categories: ["guias"]
summary: "Ajustes de autologin que uso para que AnyDesk funcione cuando la sesión corre sobre Wayland."
---
## AnyDesk sobre Wayland

AnyDesk da problemas cuando la sesión corre sobre Wayland. Estos son los ajustes que uso para dejarlo funcionando.

### GNOME con Wayland

Edita la configuración de GDM:

```bash
sudo vim /etc/gdm/custom.conf
```

Y agrega, justo debajo de la sección `[daemon]`:

```bash
AutomaticLoginEnable=true
AutomaticLogin=$USERNAME
```

### Sway puro

```bash
nano ~/.bash_profile
```

Con el mismo bloque:

```bash
[daemon]
AutomaticLoginEnable=true
AutomaticLogin=$USERNAME
```

Reinicia la sesión para que tome los cambios.
