---
title: "Método para eliminar ruido del micrófono si o si en distribuciones Linux"
date: 2020-12-10T20:08:06-06:00
draft: true
tags: ["arch", "audio"]
categories: ["guias"]
summary: "MÉTODO PARA ELIMINAR RUIDO DEL MICRÓFONO SI O SI EN DISTRIBUCIONES LINUX: Editamos el archivo: sudo nano…"
---
Editamos el archivo:

```
sudo nano /etc/pulse/default.pa
```

Agregamos las siguientes 2 lineas al final del archivo

```
load-module module-echo-cancel source_name=noiseless 
set-default-source noiseless
```

Aplicamos cambios

```
pulseaudio -k
```

**NOTA:** después de todo, debe reiniciar el computador.
