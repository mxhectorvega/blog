---
title: "Instalar Google Chrome en Fedora Silverblue"
date: 2020-11-30T03:25:48-06:00
draft: false
tags: ["fedora", "silverblue", "chrome", "rpm-ostree"]
categories: ["guias"]
summary: "Cómo descargar el RPM de Chrome beta, instalarlo con rpm-ostree y quitar Firefox preinstalado."
---
## Descargar el RPM

```bash
cd Descargas
wget https://dl.google.com/linux/direct/google-chrome-beta_current_x86_64.rpm
```

## Instalarlo con rpm-ostree

```bash
rpm-ostree install google-chrome-beta_current_x86_64.rpm
```

## Quitar Firefox preinstalado (opcional)

```bash
rpm-ostree override remove firefox
systemctl reboot
```

Recuerda reiniciar después de cualquier cambio hecho con `rpm-ostree`.
