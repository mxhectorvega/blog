---
title: "Configura todo el so en español después de instalar Arch Linux con el script oficial del"
date: 2022-01-07T01:40:54-06:00
draft: true
tags: ["arch"]
categories: ["guias"]
summary: "Configura todo el SO en español después de instalar ArchLInux con el script oficial del live.iso (aun sigue sin…"
---
```
sudo tee /etc/locale.conf <<EOF
LANG="es_MX.UTF-8"
LC_CTYPE="es_MX.UTF-8"
LC_NUMERIC="es_MX.UTF-8"
LC_TIME="es_MX.UTF-8"
LC_COLLATE="es_MX.UTF-8"
LC_MONETARY="es_MX.UTF-8"
LC_MESSAGES="es_MX.UTF-8"
LC_PAPER="es_MX.UTF-8"
LC_NAME="es_MX.UTF-8"
LC_ADDRESS="es_MX.UTF-8"
LC_TELEPHONE="es_MX.UTF-8"
LC_MEASUREMENT="es_MX.UTF-8"
LC_IDENTIFICATION="es_MX.UTF-8"
LC_ALL=
EOF

sudo tee /etc/locale.gen <<EOF
es_MX.UTF-8 UTF-8
EOF

sudo localectl set-locale LANG=es_MX.UTF-8
sudo locale-gen
sudo timedatectl set-timezone America/Mexico_City
sudo timedatectl set-ntp yes
```
