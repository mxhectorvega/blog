---
title: "Instalar GNOME minimal en Fedora Everything sin inflar el sistema"
date: 2021-04-27T23:10:38-06:00
draft: false
tags: ["fedora", "gnome", "linux", "guia"]
categories: ["guias"]
summary: "Guía para dejar un Fedora con GNOME funcional instalando solo lo necesario, desde la ISO de Fedora Everything hasta el arranque gráfico."
---
## Qué vamos a hacer

Dejar un Fedora con GNOME funcional, pero sin cargar todo lo que trae una instalación completa. La idea es quedarnos con lo mínimo y que el sistema arranque ligero.

### 1. Descargar la ISO

Baja la imagen más reciente de **Fedora Everything** desde [https://alt.fedoraproject.org](https://alt.fedoraproject.org) y prepárala en una USB para poder instalar el sistema desde ahí.

### 2. Instalación

El instalador es gráfico, así que elige una instalación personalizada. Si lo haces en una máquina virtual, no olvides marcar en *Software adicional* la casilla **[X] Agentes invitados**.

### 3. Paquetes base

Antes de tocar el escritorio, instala la compatibilidad básica:

```bash
sudo dnf install @base-x
sudo dnf group install multimedia
sudo dnf group install hardware-support
```

### 4. El escritorio

Ahora sí, el entorno minimal:

```bash
sudo dnf install gdm gnome-session gnome-shell gnome-control-center gnome-software gnome-terminal nautilus
```

### 5. Arrancar en modo gráfico

```bash
sudo systemctl set-default graphical.target
```

### 6. Repositorios

Los repos **Testing, Fusion y Privativos** los puedes activar desde la terminal o desde la configuración de la propia tienda de software de GNOME. De la misma forma puedes agregar los repos de Flatpak (estables y betas), ya que Fedora Everything viene listo para instalar esos paquetes si así lo decides.

**NOTA:** normalmente estas instalaciones se hacen con cable de red, porque de entrada no se cuentan con los drivers de wifi en un portátil. Si tu wifi se detecta automáticamente, instala el paquete `nmtui` (NetworkManager-tui) para gestionar las redes inalámbricas.

**CREDITOS:** @darch7 @mxhectorvega

*Actualizado (2026): Fedora 34 y GNOME 40 ya están fuera de soporte; usa la versión actual de Fedora Everything y de GNOME. También cambié `dnf groupinstall` por `dnf group install`, que es la forma vigente (la anterior sigue funcionando pero está deprecada).*
