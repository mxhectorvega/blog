---
title: "Controladores de impresora de red en GNU/Linux: la comparativa que hice en video"
date: 2023-11-04T07:56:57-07:00
draft: false
tags: ["impresoras", "cups", "gnu-linux", "fedora", "arch", "linux-mint", "video"]
categories: ["video"]
summary: "Linux Mint, Fedora y Arch Linux, la misma impresora de red y el mismo usuario nuevo. La diferencia no es el sistema: es que tan facil o dificil es resolver un controlador que no viene soportado. Acompana al video del mismo nombre."
---

Este post acompana al video **Solución definitiva a los controladores para impresoras de red en GNU Linux** (33:11, publicado el 4 de noviembre de 2023). La idea del video es simple y por eso sirve: la misma impresora de red, el mismo tipo de usuario —alguien que viene de Windows y nunca abrió una terminal— y tres distribuciones para ver qué tan fácil o difícil es el camino.

## Qué resuelve

El problema doméstico clásico: compraste una impresora de red, Windows la detecta, y en Linux "no imprime". No es que Linux no imprima: es que el controlador de esa impresora **no viene incluido**, y eso deja al usuario atorado en un paso que ningún manual traduce.

El video arranca explicando qué es un controlador (los archivos que comunican el hardware con el kernel y, de ahí, contigo) y después hace lo que casi nadie: ponerse en el lugar del usuario nuevo.

## Lo que cubre el video

```text
00:50  primera prueba: Linux Mint recien instalado
       (controlador incluido, el caso facil)
05:38  Fedora: que hace falta instalar para administrar impresoras
11:15  el driver del fabricante y cuando se necesita
12:30  Arch Linux: el caso completo, que si requiere trabajo
23:08  CUPS y los servicios de impresion
25:04  el driver por AUR (paru) y el enlace del filtro
32:37  cierre: la diferencia real entre las tres
```

## Los pasos, para copiar y pegar

Como los dejé en la descripción del video:

**Fedora**

```bash
sudo dnf -y install system-config-printer
# y el buscador de drivers del fabricante (Epson) para bajar el .rpm
```

**Arch Linux**

```bash
# software necesario
sudo pacman -S system-config-printer --needed
sudo pacman -S cups cups-pdf --needed

# permisos al usuario para administrar impresoras
sudo gpasswd -a $(whoami) sys
sudo gpasswd -a $(whoami) wheel
sudo gpasswd -a $(whoami) root
sudo gpasswd -a $(whoami) lp

# servicios
sudo systemctl enable --now cups

# driver del fabricante (AUR)
paru -S epson-inkjet-printer-202101w

# el enlace del filtro, que es el paso que se olvida
sudo ln -s /opt/epson-inkjet-printer-202101w/cups/lib/filter/epson_inkjet_printer_filter \
           /usr/lib/cups/filter/epson_inkjet_printer_filter
```

**Linux Mint**

No hizo falta nada: el controlador estaba soportado de fábrica. Ese es, para este caso, todo el argumento del video.

## Notas y requisitos

- **El enlace del filtro es el paso que rompe todo si se salta.** El driver queda instalado y CUPS no lo encuentra: sin ese symlink, la impresora aparece y no imprime.
- **Los permisos del usuario importan.** Agregarse a los grupos de impresión evita tener que hacer todo como administrador.
- **El driver del fabricante se busca en su sitio**, no en un repositorio cualquiera: es el archivo que traduce la impresora a algo que CUPS entienda.

## Lo que diría hoy

- **La conclusión del video sigue siendo válida**: si quieres que una impresora de red "solo funcione", la distribución con el controlador incluido te ahorra la tarde. Si quieres control, la que te obliga a instalarlo te enseña cómo funciona.
- **Nombres de paquetes y versiones envejecen.** Antes de copiar, verifica que el paquete del driver exista en tu distribución tal como se llama aquí.
- **Ese paso final (el filtro) no es de Arch: es del driver.** En cualquier distribución donde instales el driver del fabricante a mano, revisa dónde dejó sus filtros y si CUPS los está viendo.

## Ver también

- [Instalar y configurar la impresora Brother por USB](/posts/instalacion-y-configuracion-de-impresora-brother-dcp-t7-2026/) — el mismo problema, resuelto en la practica con mi impresora de casa.
- [Instalar apps en Windows desde la terminal](/posts/instalar-apps-windows-terminal-winget-video-2020/) — el otro video del canal sobre instalar software sin instaladores.
