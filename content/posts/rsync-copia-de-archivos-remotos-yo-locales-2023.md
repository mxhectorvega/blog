---
title: "RSYNC (copia de archivos remotos y/o locales)"
date: 2023-12-26T12:33:27-06:00
draft: true
tags: ["arch", "terminal", "redes"]
categories: ["guias"]
summary: "RSYNC (copia de archivos remotos y/o locales) -v Salida verbose, mostrando información detallada sobre la…"
---
```
-v
```

 Salida verbose, mostrando información detallada sobre la transferencia. 

```
-r
```

 copiar datos de forma recursiva (pero no conservas marcas de tiempo y permiso mientras se transfieren datos. 

```
-a
```

 Modo de archivo, que permite copiar archivos de forma recursiva y también conserva enlaces simbólicos, permisos de archivos, propiedad de usuarios y grupos, y marcas de tiempo. 

```
-z
```

 Comprimir archivos durante la transferencia para reducir el uso de la red. 

```
-h
```

 Números de salida legibles por el ser humano en un formato legible por el hombre. 

```
-P
```

 Mostrar progreso durante la transferencia. 

**Ejemplos:**

Local: 

```shell
rsync -avzh -P /media/datos $HOME/datos
```

Remoto: 

```shell
rsync -avzh -P /media/datos server@0.0.0.0:/home/server/datos
```

![RSYNC (copia de archivos remotos y/o locales)](/images/telegram/photo_240@26-12-2023_12-33-27.jpg)
