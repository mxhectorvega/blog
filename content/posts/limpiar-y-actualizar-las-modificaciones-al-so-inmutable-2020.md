---
title: "Limpiar y actualizar las modificaciones al so inmutable de Fedora silverblue"
date: 2020-12-02T18:45:29-06:00
draft: true
tags: ["fedora", "terminal"]
categories: ["guias"]
summary: "LIMPIAR Y ACTUALIZAR LAS MODIFICACIONES AL SO INMUTABLE DE FEDORA SILVERBLUE rpm-ostree status rpm-ostree -r cleanup…"
---
```
rpm-ostree status
rpm-ostree -r cleanup
```

**NOTA:** esto es para que las modificaciones a la imagen del sistema no se vean repetidas o duplicadas en cada modificación en el arranque del sistema, para comprobar que se haya echo bien el proceso debe escribir en la terminal rpm-ostree status y solo sebe verse una rama layer y local
