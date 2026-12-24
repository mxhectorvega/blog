---
title: "Minecraft bedrock edition en Arch Linux nativo? apk?"
date: 2023-04-15T17:29:51-06:00
draft: true
tags: ["arch", "git"]
categories: ["guias"]
summary: "MINECRAFT BEDROCK EDITION EN ARCHLINUX NATIVO? APK? Importante: la version flatpak desde el año pasado da error…"
---
Importante**: *la version flatpak desde el año pasado da error ".zip", así como del repositorio AUR, también da error de compilación, ambas no se ha corregido el BUG.*

Descargamos el .appimage:

```
wget https://github.com/minecraft-linux/appimage-builder/releases/download/v0.9.0-713/Minecraft_Bedrock_Launcher-x86_64-v0.9.0.713.AppImage
```

Instalamos el administrador de appimage's:

```
paru -S appimagelauncher --noconfirm
```

Ejecutamos por primera vez el archivo para poder integrarlo como aplicación nativa:

```
./Minecraft_Bedrock_Launcher-x86_64-v0.9.0.713.AppImage
```

**NOTA:** Tiene que tener comprada la app con su cuenta google para poder descargar desde "mpce launcher" (Minecraft Bedrock Launcher) el .apk funcional para PC.

**FUENTE:** [mcpelauncher.readthedocs.io/en/latest/getting_started/index.html#appimage](mcpelauncher.readthedocs.io/en/latest/getting_started/index.html#appimage)

![Minecraft bedrock edition en Arch Linux nativo? apk?](/images/telegram/photo_216@15-04-2023_17-29-51.jpg)
