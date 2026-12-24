---
title: "Instalar gestor de paquetes chocolatey en Windows 10"
date: 2021-06-11T23:32:12-06:00
draft: true
tags: ["terminal", "windows"]
categories: ["guias"]
summary: "INSTALAR GESTOR DE PAQUETES CHOCOLATEY EN WINDOWS 10 INTRO: Cocolatey es un gestor de paquetes alternativo y con…"
---
INTRO:** Cocolatey es un gestor de paquetes alternativo y con esteroides para Windows 10, ya sea que instale la tienda GUI o solo usar la línea de comandos para gestionar su software.

1. Abrir un PowerShell como administrador.

2. Ejecutar la siguiente linea:
`Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))`

3. Instalar la tienda GUI
`choco install chocolateygui`

**NOTA:** para gestionar los paquetes desde la terminal PowerShell siempre tiene que ser como administrador y la tienda GUI como usuario normal

![Instalar gestor de paquetes chocolatey en Windows 10](/images/telegram/photo_67@11-06-2021_23-32-12.jpg)
