---
title: "Instalar Spotify con bloqueo de anuncios en Fedora"
date: 2021-05-07T23:14:52-06:00
draft: false
tags: ["fedora", "spotify", "dnf", "adblock"]
categories: ["guias"]
summary: "Guía para instalar Spotify desde el repo de negativo17 y compilar spotify-adblock para quitar los anuncios, con su lanzador propio."
---
## Añadir el repositorio

```bash
sudo dnf config-manager --add-repo=https://negativo17.org/repos/fedora-spotify.repo
```

## Instalar Spotify

```bash
sudo dnf install -y spotify-client
```

## Clonar y compilar Adblock for Spotify

```bash
git clone https://github.com/abba23/spotify-adblock-linux.git ; cd spotify-adblock-linux ; wget -O cef.tar.bz2 https://cef-builds.spotifycdn.com/cef_binary_88.1.6%2Bg4fe33a1%2Bchromium-88.0.4324.96_linux64_minimal.tar.bz2 ; tar -xf cef.tar.bz2 --wildcards '*/include' --strip-components=1 ; make ; sudo make install
```

## Crear el lanzador de Spotify con adblock

```bash
sudo su

cat > /usr/share/applications/spotify-adblock.desktop <<EOF
[Desktop Entry]
Type=Application
Name=Spotify (adblock)
GenericName=Music Player
Icon=spotify
TryExec=spotify
Exec=env LD_PRELOAD=/usr/local/lib/spotify-adblock.so spotify %U
Terminal=false
MimeType=x-scheme-handler/spotify;
Categories=Audio;Music;Player;AudioVideo;
StartupWMClass=spotify
EOF
```

*Actualizado (2026): en Fedora 41 y posteriores el gestor es DNF5, donde el comando del repo cambia a `sudo dnf config-manager addrepo --from-repofile=https://negativo17.org/repos/fedora-spotify.repo`. Además, la versión de CEF del comando de compilación es antigua: revisa el README de spotify-adblock-linux para usar la versión que pida el proyecto ahora.*

![Instalar Spotify con bloqueo de anuncios en Fedora](/images/telegram/photo_60@07-05-2021_23-14-52.jpg)
