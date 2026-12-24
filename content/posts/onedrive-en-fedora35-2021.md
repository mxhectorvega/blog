---
title: "OneDrive en Fedora: sincronización desde la terminal"
date: 2021-10-24T20:49:11-06:00
draft: false
tags: ["fedora", "onedrive", "cli", "sincronizacion", "systemd"]
categories: ["guias"]
summary: "Cómo instalar y usar el cliente oficial de OneDrive en Fedora, que solo existe como herramienta de línea de comandos, con sincronización manual y automática."
---
El cliente oficial de OneDrive para Linux existe únicamente como herramienta de línea de comandos: desde la shell descarga, sincroniza y actualiza localmente una sola cuenta.

## Instalar el paquete

```bash
sudo dnf install onedrive
```

## Primer arranque

```bash
onedrive
```

## Sincronizar

Para bajar los cambios de la nube:

```bash
onedrive --synchronize
```

Y si quieres forzar una resincronización completa después de mover o cambiar archivos:

```bash
onedrive --synchronize --resync
```

## Sincronización automática

```bash
systemctl --user enable onedrive
systemctl --user start onedrive
```

**Nota:** si la sincronización falla, puedes reiniciarla así:

```bash
systemctl --user stop onedrive
onedrive --synchronize --resync
systemctl --user start onedrive
onedrive --logout
```

*Actualizado (2026): la entrada original era para Fedora 35; el paquete sigue en los repositorios oficiales y se instala igual en versiones actuales (Fedora 43 o posterior). Cambié `su -c` por `sudo`, que es la forma recomendada hoy.*

![OneDrive en Fedora: sincronización desde la terminal](/images/telegram/photo_107@24-10-2021_20-49-11.jpg)
