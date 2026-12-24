---
title: "Spotify con adblock en Fedora Silverblue"
date: 2021-09-06T15:04:02-06:00
draft: false
tags: ["fedora", "silverblue", "spotify", "adblock", "toolbox"]
categories: ["guias"]
summary: "Guía para compilar e instalar un bloqueador de anuncios para Spotify en Fedora Silverblue usando Toolbox."
---
## Preparar Toolbox e instalar dependencias

Primero, entra a un contenedor Toolbox:

```bash
toolbox enter
```

Dentro, instala las herramientas necesarias y añade Flathub:

```bash
sudo dnf install -y flatpak make gcc git wget tar
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
sudo dnf groupinstall -y "Development-Tools"
```

## Compilar spotify-adblock

Clona el repositorio y compila el bloqueador:

```bash
git clone https://github.com/abba23/spotify-adblock-linux.git
cd spotify-adblock-linux
wget -O cef.tar.bz2 https://cef-builds.spotifycdn.com/cef_binary_88.1.6%2Bg4fe33a1%2Bchromium-88.0.4324.96_linux64_minimal.tar.bz2
tar -xf cef.tar.bz2 --wildcards '*/include' --strip-components=1
make
sudo make install
```

## Instalar Spotify y configurar el bloqueador

Instala Spotify desde Flathub y copia la biblioteca compilada:

```bash
flatpak install flathub com.spotify.Client -y
mkdir -p ~/.spotify-adblock
cp spotify-adblock.so ~/.spotify-adblock
flatpak override --user --filesystem="~/.spotify-adblock/spotify-adblock.so" com.spotify.Client
```

## Crear el lanzador personalizado

Sal de Toolbox:

```bash
logout
```

Abre el gestor de archivos y ve a `~/.local/share/applications`. Allí, abre una terminal y crea el archivo:

```bash
nano Spotify-adblock.desktop
```

Pega el siguiente contenido:

```ini
[Desktop Entry]
Type=Application
Name=Spotify (adblock)
GenericName=Music Player
Icon=com.spotify.Client
Exec=flatpak run --file-forwarding --command=sh com.spotify.Client -c 'eval "$(sed s#LD_PRELOAD=#LD_PRELOAD=$HOME/.spotify-adblock/spotify-adblock.so:#g /app/bin/spotify)"' @@u %U @@
Terminal=false
MimeType=x-scheme-handler/spotify;
Categories=Audio;Music;Player;AudioVideo;
StartupWMClass=spotify
```

Guarda con `Ctrl+O` y cierra con `Ctrl+X`.

Si prefieres no crear el lanzador, puedes ejecutar Spotify con el bloqueador directamente desde la terminal:

```bash
flatpak run --file-forwarding --command=sh com.spotify.Client -c 'eval "$(sed s#LD_PRELOAD=#LD_PRELOAD=$HOME/.spotify-adblock/spotify-adblock.so:#g /app/bin/spotify)"' @@u %U @@
```

¡Listo! Tendrás dos entradas de Spotify: usa la que dice "adblock". La otra puedes moverla a una carpeta para que no estorbe.

**Nota:** Como el bloqueador se ejecuta dentro de Toolbox, para actualizar el flatpak de Spotify deberás entrar manualmente a Toolbox y ejecutar:

```bash
flatpak update
```
