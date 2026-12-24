---
title: "Comando “ss”, que el sysadmin usa para administrar la red"
date: 2024-04-04T18:27:58-06:00
draft: true
tags: ["terminal", "redes", "homelab"]
categories: ["guias"]
summary: "COMANDO “SS”, QUE EL SYSADMIN USA PARA ADMINISTRAR LA RED Utilidad para investigar sockets y que se utiliza para…"
---
Utilidad para investigar sockets y que se utiliza para volcar estadísticas de dichos sockets. Permite mostrar información similar a netstat.

Ejemplo: 

```shell
sudo ss -tulwn | grep LISTEN
```

`-t` 
Mostrar solo sockets TCP en Linux

`-u` 
Mostrar solo sockets UDP en Linux

`-l` 
Mostrar tomas de escucha (por ejemplo, el puerto TCP 22 es abierto por el servidor SSHD)

`-p` 
Lista el nombre del proceso que abrió el socket

`-n` 
No resuelve los nombres de servicio

**Nota:** si quieres cerrar un puerto usa ejemplo: `sudo ufw deny 8080` (para bloquear) y `sudo ufw allow 8080` (para autorizar).

![Comando “ss”, que el sysadmin usa para administrar la red](/images/telegram/photo_245@04-04-2024_18-27-58.jpg)
