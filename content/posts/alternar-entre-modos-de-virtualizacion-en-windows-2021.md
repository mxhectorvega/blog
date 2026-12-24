---
title: "Alternar entre modos de virtualizacion en Windows"
date: 2021-05-25T06:45:43-06:00
draft: true
tags: ["arch", "windows"]
categories: ["guias"]
summary: "ALTERNAR ENTRE MODOS DE VIRTUALIZACION EN WINDOWS Si desea utilizar vmware utilice este comando en CMD y reinicie el…"
---
Si desea utilizar vmware utilice este comando en CMD y reinicie el sistema:

```
bcdedit /set hypervisorlaunchtype off
```

Si desea utilizar hyper-v:

```
bcdedit /set hypervisorlaunchtype auto
```

Para habilitar modo UEFI agregar en la linea 3 del archivo Documents/Virtual Machines/*.vmx

```
firmware = "efi"
```

**NOTA:** Hyper-v y Vmvare todavía no trabajan juntos

![Alternar entre modos de virtualizacion en Windows](/images/telegram/photo_62@25-05-2021_06-45-43.jpg)
