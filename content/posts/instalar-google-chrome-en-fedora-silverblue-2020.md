---
title: "Instalar google Chrome en Fedora silverblue"
date: 2020-11-30T03:25:48-06:00
draft: true
tags: ["fedora", "terminal"]
categories: ["guias"]
summary: "INSTALAR GOOGLE CHROME EN FEDORA SILVERBLUE: Descargar chrome: cd Descarga wget…"
---
Descargar chrome:

```
cd Descarga
wget https://dl.google.com/linux/direct/google-chrome-beta_current_x86_64.rpm
```

Instalarlo desde terminal

```
rpm-ostree install google-chrome-beta_current_x86_64.rpm
```

Si quieres remover Firefox pre-instalado aplica lo siguiente:

```
rpm-ostree override remove firefox
systemctl reboot
```
