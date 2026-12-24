---
title: "Cambiar resolucion de Linux en hyper-v Windows"
date: 2021-05-20T15:59:33-06:00
draft: true
tags: ["video", "windows"]
categories: ["guias"]
summary: "CAMBIAR RESOLUCION DE LINUX EN HYPER-V WINDOWS sudo grubby --update-kernel=ALL --args=\"video=hyperv_fb:1900x1080\""
---
```
sudo grubby --update-kernel=ALL --args="video=hyperv_fb:1900x1080"
```
