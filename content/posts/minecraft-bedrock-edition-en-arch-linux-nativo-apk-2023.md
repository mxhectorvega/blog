---
title: "Minecraft Bedrock Edition en Arch Linux: ¿nativo o APK?"
date: 2023-04-15T17:29:51-06:00
draft: false
tags: ["minecraft", "arch linux", "appimage", "gaming"]
categories: ["guias"]
summary: "Cómo instalar Minecraft Bedrock en Arch Linux usando el AppImage del launcher, con las advertencias sobre Flatpak y AUR."
---
**Importante:** la versión Flatpak lleva desde el año pasado dando error de ".zip", y la del repositorio AUR también falla al compilar; en ambas el bug sigue sin corregirse.

Descargamos el `.AppImage`:

```bash
wget https://github.com/minecraft-linux/appimage-builder/releases/download/v0.9.0-713/Minecraft_Bedrock_Launcher-x86_64-v0.9.0.713.AppImage
```

Instalamos el administrador de AppImages:

```bash
paru -S appimagelauncher --noconfirm
```

Ejecutamos el archivo por primera vez para integrarlo como aplicación nativa:

```bash
./Minecraft_Bedrock_Launcher-x86_64-v0.9.0.713.AppImage
```

**Nota:** necesitas tener comprada la app con tu cuenta de Google para poder descargar desde el launcher (Minecraft Bedrock Launcher) el `.apk` funcional para PC.

**Fuente:** [mcpelauncher.readthedocs.io/en/latest/getting_started/index.html#appimage](mcpelauncher.readthedocs.io/en/latest/getting_started/index.html#appimage)

![Minecraft Bedrock Edition en Arch Linux: ¿nativo o APK?](/images/telegram/photo_216@15-04-2023_17-29-51.jpg)
