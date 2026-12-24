---
title: "El comando ss para administrar la red"
date: 2024-04-04T18:27:58-06:00
draft: false
tags: ["linux", "redes", "sysadmin", "comandos"]
categories: ["guias"]
summary: "Qué es la utilidad ss, para qué sirve investigar sockets y cómo leer sus opciones más usadas, además de bloquear puertos con ufw."
---
`ss` es una utilidad para investigar sockets y volcar sus estadísticas. Muestra información parecida a la del clásico `netstat`, pero más rápido y con más detalle.

Ejemplo:

```bash
sudo ss -tulwn | grep LISTEN
```

`-t`
Muestra solo sockets TCP en Linux.

`-u`
Muestra solo sockets UDP en Linux.

`-l`
Muestra los sockets en escucha (por ejemplo, el puerto TCP 22 lo abre el servidor SSHD).

`-p`
Lista el nombre del proceso que abrió el socket.

`-n`
No resuelve los nombres de servicio.

**Nota:** si quieres cerrar un puerto, por ejemplo el 8080, usa `sudo ufw deny 8080` para bloquearlo y `sudo ufw allow 8080` para volver a autorizarlo.

![El comando ss para administrar la red](/images/telegram/photo_245@04-04-2024_18-27-58.jpg)
