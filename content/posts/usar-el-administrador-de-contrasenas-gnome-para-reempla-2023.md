---
title: "Usar el administrador de contraseñas GNOME para reemplazar \"ssh-askpass\" en"
date: 2023-10-08T14:42:45-06:00
draft: true
tags: ["arch", "gnome", "virtualizacion"]
categories: ["guias"]
summary: "USAR EL ADMINISTRADOR DE CONTRASEÑAS GNOME PARA REEMPLAZAR \"SSH-ASKPASS\" EN VIRT-MANAGER QEMU PARA GESTIONAR…"
---
Instalar el administrador de contraseñas gnome:

```
sudo pacman -S seahorse
```

Crear enlace simbólico:

```
sudo ln -s /usr/lib/seahorse/ssh-askpass /usr/lib/ssh/ssh-askpass
```

**Nota 1**: con esto se soluciona agregar una llave segura ssh en el cliente.

**Nota 2:** El paquete en distribuciones derivadas de RHEL se llama `gnome-ssh-askpass`
