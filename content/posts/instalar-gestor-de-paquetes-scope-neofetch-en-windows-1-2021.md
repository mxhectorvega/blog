---
title: "Instalar Scoop y Fastfetch en Windows"
date: 2021-05-20T13:08:55-06:00
draft: false
tags: ["windows", "scoop", "powershell", "cli"]
categories: ["guias"]
summary: "Scoop trae un gestor de paquetes a Windows sin permisos de administrador; instalamos git y fastfetch."
---
En Windows también se puede tener un gestor de paquetes decente. Scoop instala herramientas de línea de comandos sin pedir permisos de administrador y sin ensuciar el sistema.

## Instalar Scoop

Abre PowerShell (normal, sin administrador) y ejecuta:

powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
irm get.scoop.sh | iex


## Instalar git y fastfetch

powershell
scoop install git
scoop install fastfetch


Git hace falta porque Scoop lo usa para agregar buckets.

*Actualizado (2026): neofetch quedó abandonado en 2024 (su repositorio está archivado), así que ahora instalamos fastfetch, que sigue mantenido y es más rápido. También cambió la forma de instalar Scoop: hoy se usa `irm get.scoop.sh | iex` en lugar del `iex (new-object net.webclient).downloadstring(...)` de antes. Y ojo: Windows 10 dejó de recibir soporte en octubre de 2025; Scoop sigue funcionando ahí, pero lo recomendable ya es Windows 11.*

![Instalar Scoop y Fastfetch en Windows](/images/telegram/photo_61@20-05-2021_13-08-55.jpg)
