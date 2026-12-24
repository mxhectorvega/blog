---
title: "Como usar e instalar Arch Linux con la ultima versión de archinstall (el instalador TUI"
date: 2022-04-01T21:11:12-06:00
draft: true
tags: ["arch", "git", "python"]
categories: ["guias"]
summary: "COMO USAR E INSTALAR ARCHLINUX CON LA ULTIMA VERSIÓN DE ARCHINSTALL (EL INSTALADOR TUI OFICIAL) Desde el live.iso:…"
---
Desde el live.iso:

```
pacman -Sy; pacman -S git python-pip
pip uninstall installarch
git clone https://github.com/archlinux/archinstall
cd archinstall
git checkout v2.4.0.rc2
python setup.py install
python -m archinstall
```

![Como usar e instalar Arch Linux con la ultima versión de archinstall (el instalador TUI](/images/telegram/photo_141@01-04-2022_21-11-12.jpg)
