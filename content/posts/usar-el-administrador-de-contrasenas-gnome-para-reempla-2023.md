---
title: "Usar el gestor de contraseñas de GNOME para reemplazar ssh-askpass"
date: 2023-10-08T14:42:45-06:00
draft: false
tags: ["arch linux", "gnome", "ssh", "seahorse"]
categories: ["guias"]
summary: "Cómo usar Seahorse (el gestor de contraseñas de GNOME) como ssh-askpass en Arch Linux con un enlace simbólico."
---
Cuando el cliente SSH pide la passphrase de una llave, normalmente aparece `ssh-askpass`. Podemos usar en su lugar el gestor de contraseñas de GNOME (Seahorse).

## Instalar Seahorse

```bash
sudo pacman -S seahorse
```

## Crear el enlace simbólico

```bash
sudo ln -s /usr/lib/seahorse/ssh-askpass /usr/lib/ssh/ssh-askpass
```

**Nota 1:** con esto se soluciona el problema al agregar una llave SSH segura en el cliente.

**Nota 2:** en distribuciones derivadas de RHEL el paquete se llama `gnome-ssh-askpass`.
