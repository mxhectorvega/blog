---
title: "Instale PARU AUR helper escrito en rust."
date: 2022-04-25T20:49:13-06:00
draft: true
tags: ["arch", "git"]
categories: ["guias"]
summary: "Instale Paru AUR helper escrito en RUST. cd ; git clone https://aur.archlinux.org/paru-bin.git ; cd paru-bin ;…"
---
```
cd ; git clone https://aur.archlinux.org/paru-bin.git ; cd paru-bin ; makepkg -si --noconfirm ; cd ; rm -rf paru-bin

sudo sed -i "s/#BottomUp/BottomUp/g" /etc/paru.conf
```
