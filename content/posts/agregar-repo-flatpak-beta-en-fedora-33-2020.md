---
title: "Agregar el repositorio beta de Flathub en Fedora"
date: 2020-12-09T00:10:50-06:00
draft: false
tags: ["fedora", "flatpak", "flathub", "linux"]
categories: ["guias"]
summary: "Cómo añadir el repositorio beta de Flathub en Fedora para probar versiones en desarrollo de tus aplicaciones."
---
## Un repo aparte para las versiones de prueba

Flathub mantiene un repositorio beta separado del principal, donde se publican versiones en desarrollo de algunas aplicaciones. Para tenerlo disponible en Fedora basta con añadirlo una sola vez:

```bash
flatpak remote-add --if-not-exists flathub-beta https://flathub.org/beta-repo/flathub-beta.flatpakrepo
```

A partir de ahí puedes instalar desde ese remoto indicándolo explícitamente:

```bash
flatpak install flathub-beta <app-id>
```

Ten en cuenta que son versiones en pruebas: pueden fallar o cambiar sin aviso.

*Actualizado (2026): Fedora 33 ya está sin soporte, pero el comando sigue siendo el mismo en las versiones actuales de Fedora y el repositorio beta de Flathub sigue disponible.*
