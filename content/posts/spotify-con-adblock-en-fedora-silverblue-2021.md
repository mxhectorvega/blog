---
title: "Spotify con adblock en Fedora silverblue"
date: 2021-09-06T15:04:02-06:00
draft: true
tags: ["fedora", "terminal", "audio", "video", "git"]
categories: ["guias"]
summary: "SPOTIFY CON ADBLOCK EN FEDORA SILVERBLUE Entramos a toolbox y instalamos lo necesario toolbox enter sudo dnf install…"
---
* Entramos a toolbox y instalamos lo necesario

```
toolbox enter 

sudo dnf install -y flatpak make gcc && flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo && sudo dnf install -y git wget tar && sudo dnf groupinstall -y "Development-Tools"
```

`git clone https://github.com/abba23/spotify-adblock-linux.git && cd spotify-adblock-linux && wget -O cef.tar.bz2 https://cef-builds.spotifycdn.com/cef_binary_88.1.6%2Bg4fe33a1%2Bchromium-88.0.4324.96_linux64_minimal.tar.bz2 && tar -xf cef.tar.bz2 --wildcards '*/include' --strip-components=1 && make && sudo make install` 

* Instalamos spotify 

`flatpak install flathub com.spotify.Client -y && mkdir -p ~/.spotify-adblock && cp spotify-adblock.so ~/.spotify-adblock && flatpak override --user --filesystem="~/.spotify-adblock/spotify-adblock.so" com.spotify.Client`

* Haremos el launcher

sal de toolbox 

`logout`

abre nautilus y vete a .local/share/applications , dentro de la carpeta click segundo abrir terminal y escribe...

```
nano Spotify-adblock.desktop
```

adentro pegaras esto...

```
[Desktop Entry]
```

`Type=Application
Name=Spotify (adblock)
GenericName=Music Player
Icon=com.spotify.Client
Exec=flatpak run --file-forwarding --command=sh com.spotify.Client -c 'eval "$(sed s#LD_PRELOAD=#LD_PRELOAD=$HOME/.spotify-adblock/spotify-adblock.so:#g /app/bin/spotify)"' @@u %U @@
Terminal=false
MimeType=x-scheme-handler/spotify;
Categories=Audio;Music;Player;AudioVideo;
StartupWMClass=spotify

ctrl + o`

(((SI NO QUIERES EJECUTABLE PUEDES EJECUTAR DESDE LA TERMINAL CON ESTE COMANDO))))

```
flatpak run --file-forwarding --command=sh com.spotify.Client -c 'eval "$(sed s#LD_PRELOAD=#LD_PRELOAD=$HOME/.spotify-adblock/spotify-adblock.so:#g /app/bin/spotify)"' @@u %U @@
```

Listo!!!!! ❤️ spotify con adblock!! ( tendras dos spotify usa el que dice adblock el otro lo puedes poner en una carpeta para que no estorbe) 

psd: como esta en toolbox ejecutandose... para actualizar el flatpak deberas entrar manualmente a toobox y actualizar por comandos `flatpak update`.
