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

## Dónde acabó esto en mi homelab (2026)

Con TotalPlay el DDNS dejó de servir para lo que lo quería. El proveedor me pone detrás de **CGNAT y doble NAT**: aunque el DNS apunte bien a mi IP pública, **no hay puerto entrante que reenviar**, así que el registro dinámico actualizado no abre nada. El ddclient (os-ddclient) de OPNsense quedó configurado con cero cuentas y lo retiré el 16 de noviembre.

Lo que sí uso hoy para publicar servicios:

- **Cloudflare Tunnel** para HTTP/HTTPS: el cloudflared corre en OPNsense y publica los hostnames bajo `mxhectorvega.qzz.io` sin abrir puertos. Ahí el “DDNS” ya no es mi problema: Cloudflare se encarga de la ruta.
- **Registros locales en AdGuard** para la LAN: `mc.mxhectorvega.qzz.io` se reescribe a `10.0.0.x` dentro de casa, así que se usa la misma dirección adentro y afuera (afuera entra por el túnel; adentro va directo).
- **DNS only vs proxied**: el blog (`blog.mxhectorvega.qzz.io`) va como CNAME a GitHub Pages en DNS-only mientras Pages emite su certificado; `examen.mxhectorvega.qzz.io` va proxied detrás de Cloudflare con Access.

Lección: el DNS dinámico es la mitad del problema. Antes de montarlo, pregunta si tu ISP te da una IP pública con puertos entrantes. Si estás en CGNAT, el túnel te resuelve más y sin depender de que la IP no cambie.

*Actualizado (2026): ddclient retirado; publicación por Cloudflare Tunnel + rewrite local en AdGuard.*
