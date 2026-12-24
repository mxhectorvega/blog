---
title: "DNS dinámico con Cloudflare en una Raspberry Pi 3"
date: 2024-07-18T20:34:52-06:00
draft: false
tags: ["dns", "cloudflare", "raspberry pi", "redes"]
categories: ["guias"]
summary: "Cómo mantener tu dominio apuntando a la IP de casa usando Cloudflare y una Raspberry Pi 3, con una guía paso a paso."
---
## El problema de la IP que cambia

Tener servicios en casa sobre una Raspberry Pi 3 está muy bien hasta que el proveedor de internet te cambia la IP pública y dejas de poder entrar desde fuera. El DNS dinámico resuelve justo eso: un script consulta tu IP cada cierto tiempo y actualiza el registro en tu proveedor de DNS.

Cloudflare tiene una API bastante cómoda para esto y no te cuesta nada extra si ya administras ahí tu dominio.

## La guía

Encontré este tutorial que lo explica con calma, pensado justo para una Raspberry Pi 3:

[https://lignux.com/guia-dns-dinamico-con-cloudflare-raspberry-pi-3/](https://lignux.com/guia-dns-dinamico-con-cloudflare-raspberry-pi-3/)

Vale la pena tenerlo a mano si quieres exponer algo en casa sin depender de servicios de DNS dinámico de terceros.
