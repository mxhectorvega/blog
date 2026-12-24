---
title: "Configura todo el sistema en español en Arch Linux"
date: 2022-01-07T01:40:54-06:00
draft: false
tags: ["arch linux", "locale", "español", "configuración"]
categories: ["guias"]
summary: "Guía para dejar todo el sistema en español (locale, teclado, zona horaria) después de instalar Arch Linux."
---
## Configura el locale

Primero, crea el archivo /etc/locale.conf con la configuración regional para México:

```bash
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
```

## Habilita el locale

Luego, habilita el locale en /etc/locale.gen:

```bash
sudo tee /etc/locale.gen <<EOF
es_MX.UTF-8 UTF-8
EOF
```

## Aplica los cambios

Finalmente, aplica la configuración y ajusta la zona horaria:

```bash
sudo localectl set-locale LANG=es_MX.UTF-8
sudo locale-gen
sudo timedatectl set-timezone America/Mexico_City
sudo timedatectl set-ntp yes
```
