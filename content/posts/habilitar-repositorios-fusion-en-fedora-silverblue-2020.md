---
title: "Habilitar repositorios fusion en Fedora silverblue"
date: 2020-12-17T17:33:49-06:00
draft: true
tags: ["fedora"]
categories: ["guias"]
summary: "HABILITAR REPOSITORIOS FUSION EN FEDORA SILVERBLUE sudo rpm-ostree install…"
---
```
sudo rpm-ostree install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
```
