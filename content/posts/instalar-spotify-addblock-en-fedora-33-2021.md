---
title: "Instalar Spotify + addblock en Fedora 33"
date: 2021-05-07T23:14:52-06:00
draft: true
tags: ["fedora", "terminal", "audio", "video", "git"]
categories: ["guias"]
summary: "INSTALAR SPOTIFY + ADDBLOCK EN FEDORA 33 ● Agrega el repositorio manualmente: sudo dnf config-manager…"
---
● Agrega el repositorio manualmente:

```
sudo dnf config-manager --add-repo=https://negativo17.org/repos/fedora-spotify.repo
```

● Ahora instala spotify:

```
sudo dnf install -y spotify-client
```

● Clona y compilal Adblock for Spotify:

```
git clone https://github.com/abba23/spotify-adblock-linux.git ; cd spotify-adblock-linux ; wget -O cef.tar.bz2 https://cef-builds.spotifycdn.com/cef_binary_88.1.6%2Bg4fe33a1%2Bchromium-88.0.4324.96_linux64_minimal.tar.bz2 ; tar -xf cef.tar.bz2 --wildcards '*/include' --strip-components=1 ; make ; sudo make install 
```

● Crear lanzador Spotify Adblock:

```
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

@mxhectorvega

![Instalar Spotify + addblock en Fedora 33](/images/telegram/photo_60@07-05-2021_23-14-52.jpg)
