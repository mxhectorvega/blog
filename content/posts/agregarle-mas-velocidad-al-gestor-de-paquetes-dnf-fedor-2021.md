---
title: "Acelerar las descargas de DNF en Fedora"
date: 2021-05-16T20:22:26-06:00
draft: false
tags: ["fedora", "dnf", "linux", "trucos"]
categories: ["guias"]
summary: "Dos líneas en /etc/dnf/dnf.conf para que DNF elija los mirrors más rápidos y descargue en paralelo."
---
Fedora viene con DNF configurado de forma bastante conservadora: usa un solo mirror, no descarga en paralelo y no elige los servidores más rápidos. Se puede afinar en dos minutos editando `/etc/dnf/dnf.conf`.

## Añadir las opciones

bash
echo "fastestmirror=true" | sudo tee --append /etc/dnf/dnf.conf
echo "max_parallel_downloads=10" | sudo tee --append /etc/dnf/dnf.conf


## Comprobar que quedó escrito

bash
cat /etc/dnf/dnf.conf


Deberías ver las líneas nuevas al final del archivo. La próxima vez que corras `sudo dnf upgrade` vas a notar la diferencia.

*Actualizado (2026): desde Fedora 41 el gestor por defecto es DNF5 y ya no soporta RPM delta, así que la línea `deltarpm=true` del apunte original sobra (esa opción ya no existe). `fastestmirror` y `max_parallel_downloads` siguen funcionando igual. Si andas en una versión vieja con DNF4, puedes añadir `deltarpm=true` sin problema.*
