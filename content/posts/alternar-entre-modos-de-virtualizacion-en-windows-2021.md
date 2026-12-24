---
title: "Alternar entre modos de virtualización en Windows"
date: 2021-05-25T06:45:43-06:00
draft: false
tags: ["windows", "vmware", "hyper-v", "virtualizacion", "bcdedit"]
categories: ["guias"]
summary: "Cómo cambiar entre VMware y Hyper-V con bcdedit y cómo activar el arranque UEFI en una máquina virtual de VMware."
---
Si quieres usar VMware, desactiva el hipervisor de Windows desde una CMD con permisos de administrador y reinicia el equipo:

```bash
bcdedit /set hypervisorlaunchtype off
```

Si lo que quieres es usar Hyper-V, vuelve a dejarlo activado:

```bash
bcdedit /set hypervisorlaunchtype auto
```

## Arranque UEFI en VMware

Para que una máquina virtual arranque en modo UEFI, agrega esta línea en la tercera línea del archivo `.vmx` de la máquina (lo encuentras en `Documents/Virtual Machines/`):

```bash
firmware = "efi"
```

**Nota:** durante años Hyper-V y VMware no pudieron convivir en el mismo equipo, por eso había que alternar entre uno y otro.

*Actualizado (2026): desde VMware Workstation 15.5.5 y las versiones recientes de Windows, ambos pueden coexistir gracias a la Windows Hypervisor Platform (WHP), así que ya no es obligatorio alternar. Los comandos de `bcdedit` siguen siendo válidos si prefieres desactivar el hipervisor.*

![Alternar entre modos de virtualización en Windows](/images/telegram/photo_62@25-05-2021_06-45-43.jpg)
