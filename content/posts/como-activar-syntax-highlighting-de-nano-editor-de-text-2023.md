---
title: "Como activar syntax highlighting de nano (editor de texto) en GNU Linux."
date: 2023-11-17T19:04:07-06:00
draft: true
tags: ["arch"]
categories: ["guias"]
summary: "COMO ACTIVAR SYNTAX HIGHLIGHTING DE NANO (EDITOR DE TEXTO) EN GNU LINUX. Editar el archivo con permisos de super…"
---
Editar el archivo con permisos de super usuario:

```
sudo nano /etc/nanorc
```

Descomentar # la linea:

```
include "/usr/share/nano/*.nanorc"
```

![Como activar syntax highlighting de nano (editor de texto) en GNU Linux.](/images/telegram/photo_236@17-11-2023_19-04-07.jpg)
