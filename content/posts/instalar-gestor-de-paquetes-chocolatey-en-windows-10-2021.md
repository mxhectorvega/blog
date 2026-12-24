---
title: "Instalar el gestor de paquetes Chocolatey en Windows 10"
date: 2021-06-11T23:32:12-06:00
draft: false
tags: ["windows", "chocolatey", "powershell", "gestor-de-paquetes"]
categories: ["guias"]
summary: "Cómo instalar Chocolatey desde PowerShell y añadir su interfaz gráfica para gestionar software en Windows."
---
**Chocolatey** es un gestor de paquetes para Windows: puedes instalar software desde la línea de comandos o desde su interfaz gráfica.

1. Abre PowerShell como administrador.

2. Ejecuta:

```bash
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```

3. Instala la tienda GUI:

```bash
choco install chocolateygui
```

**Nota:** para gestionar paquetes desde PowerShell siempre hay que abrirlo como administrador; la tienda GUI se usa como usuario normal.

*Actualizado (2026): el script de instalación ahora se sirve desde `https://community.chocolatey.org/install.ps1` (el dominio antiguo redirige). El resto del procedimiento sigue igual.*

![Instalar el gestor de paquetes Chocolatey en Windows 10](/images/telegram/photo_67@11-06-2021_23-32-12.jpg)
