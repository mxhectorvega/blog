---
title: "Instalar gestor de paquetes scope + NEOFETCH en Windows 10"
date: 2021-05-20T13:08:55-06:00
draft: true
tags: ["terminal", "windows", "git"]
categories: ["guias"]
summary: "INSTALAR GESTOR DE PAQUETES SCOPE + NEOFETCH EN WINDOWS 10 powershell Set-ExecutionPolicy RemoteSigned -scope…"
---
```
powershell Set-ExecutionPolicy RemoteSigned -scope CurrentUser

iex (new-object net.webclient).downloadstring('https://get.scoop.sh')

scoop install git

scoop install neofetch
```

![Instalar gestor de paquetes scope + NEOFETCH en Windows 10](/images/telegram/photo_61@20-05-2021_13-08-55.jpg)
