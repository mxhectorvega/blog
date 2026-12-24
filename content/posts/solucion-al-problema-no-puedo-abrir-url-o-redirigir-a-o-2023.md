---
title: "Cómo arreglar que las apps Flatpak no abran enlaces ni otras apps"
date: 2023-04-02T18:04:22-06:00
draft: false
tags: ["flatpak", "hyprland", "wayland", "xdg-desktop-portal", "arch linux"]
categories: ["guias"]
summary: "Telegram y VSCodium en Flatpak no abrían URL ni archivos dentro de Hyprland; la solución fue instalar y arrancar el portal xdg-desktop-portal-gtk."
---
## El problema

Con Telegram y VSCodium instalados como Flatpak dentro de Hyprland no podía abrir las URL con un clic, VSCodium no abría archivos individuales y tampoco lanzaba el navegador para la autenticación de GitHub y sincronizar el token.

## La solución

Instalé el portal **xdg-desktop-portal-gtk** y lo dejé arrancando junto con el gestor de ventanas desde la configuración de Hyprland:

```bash
exec-once=/usr/lib/xdg-desktop-portal-gtk
```

Con eso las apps Flatpak ya pueden salir del sandbox y comunicarse con el navegador y con el resto del escritorio.

**Nota:** el paquete **xdg-desktop-portal-wlr** solo sirve para que OBS Studio o el administrador de escritorio remoto detecten la pantalla en Wayland.

*Actualizado (2026): en Hyprland hoy lo recomendado es usar **xdg-desktop-portal-hyprland** (paquete `xdg-desktop-portal-hyprland`) para captura de pantalla y screencast, dejando **xdg-desktop-portal-gtk** como portal de respaldo para las apps GTK. **xdg-desktop-portal-wlr** quedó obsoleto para este escenario.*
