---
title: "Desactivar o activar touchpad en portátiles desde termial en caso de que ser incomodo"
date: 2020-10-05T00:26:04-06:00
draft: true
tags: ["arch", "terminal"]
categories: ["guias"]
summary: "DESACTIVAR O ACTIVAR TOUCHPAD EN PORTÁTILES DESDE TERMIAL EN CASO DE QUE SER INCOMODO PARA TRABAJAR. Desactivar:…"
---
Desactivar:

```
sudo modprobe -r psmouse
```

Activar:

```
sudo modprobe psmouse
```

Modo permanente:
Crear archivo

```
sudo vim /etc/modprobe.d/blacklist.conf
```

agregar la linea

```
blacklist psmouse
```

Nota: se puede agregar un atajo en caso de usar gestor de ventanas para su mayor eficiencia.
