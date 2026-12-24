---
title: "Cambios y actualizaciones en mi configuración de Sway"
date: 2022-03-23T12:38:33-06:00
draft: false
tags: ["sway", "wayland", "waybar", "archlinux", "dotfiles"]
categories: ["guias"]
summary: "Repaso de los ajustes que le hice a mi config de Sway: wireplumber, módulos nuevos en Waybar, soporte para laptops, brightnessctl y más."
---
Repaso de los cambios que le hice a mi configuración de Sway:

1. Reemplacé wayland-session por **wireplumber**.
2. Añadí el aviso del paquete faltante **rtkit**.
3. Integré en Waybar los módulos **update-pacman** y **microfono-control**.
4. Actualicé los módulos de Waybar del horario y del bluetooth.
5. Cambié los iconos de los espacios de trabajo en Waybar.
6. Añadí soporte para laptops: al cerrar la tapa con un monitor externo conectado, se desactiva el monitor del portátil.
7. Ajusté swayidle para apagar el monitor después de un rato de inactividad.
8. Ajusté swaylock para que ignore las contraseñas vacías al desbloquear la pantalla.
9. Ahora el touchpad se desactiva solo al conectar un ratón externo.
10. Reestructuré las reglas de las ventanas flotantes.
11. Cambié **light** por **brightnessctl** para gestionar la retroiluminación de la pantalla.
12. Añadí los paquetes **xdg-desktop-portal** y **xdg-desktop-portal-wlr** para dar soporte a OBS Studio.
13. Añadí el paquete de compatibilidad **qt5-wayland**.

*Actualizado (2026): wireplumber sigue siendo el gestor de sesión estándar de PipeWire (pipewire-media-session está obsoleto, así que el cambio sigue siendo el correcto). Si ya usas Qt6, el paquete a instalar es qt6-wayland en lugar de qt5-wayland.*

![Cambios y actualizaciones en mi configuración de Sway](/images/telegram/photo_134@23-03-2022_12-38-33.jpg)
