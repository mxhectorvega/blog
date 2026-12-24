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

## Cómo lo uso en el homelab (2026)

`ss` es lo primero que corro cuando “algo no responde”. Antes de tocar OPNsense o el compose, miro qué está escuchando y quién lo abrió:

```bash
# todo lo que escucha, con proceso (TCP + UDP)
sudo ss -tulpn

# solo TCP en escucha, sin resolver nombres
sudo ss -tln

# ¿está abierto el 53? (AdGuard en CT202)
sudo ss -ulpn | grep ':53'

# conexiones establecidas a un puerto de servicio
ss -tn state established '( dport = :8090 )'
```

Algunos flags que se me quedaron grabados:

- `-p`: proceso dueño del socket (necesita root para ver todos).
- `-4` / `-6`: limitar a IPv4/IPv6.
- `-a`: todas las conexiones, no solo las que escuchan.
- `-s`: resumen de estadísticas (útil para ver cuántas están en TIME_WAIT antes de sospechar del firewall).
- `-i`: información interna del socket (rtt, retransmisiones); con `-t` te dice si un enlace va mal.

En el homelab me sirvió para confirmar qué puertos exponía cada contenedor antes de publicarlos por el túnel y para distinguir “el servicio no está corriendo” de “está corriendo en otra interfaz”. Y el `ufw` de la nota: en el T430 quedó restringido a 22 y 8642 solo desde `10.0.0.x`.

*Actualizado (2026): agregado el uso real en el homelab y los flags que más uso.*
