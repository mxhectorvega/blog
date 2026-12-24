---
title: "Reemplazar terminal GNOME por tilix en silverblue"
date: 2020-12-02T18:41:32-06:00
draft: true
tags: ["fedora", "terminal", "gnome"]
categories: ["guias"]
summary: "REEMPLAZAR TERMINAL GNOME POR TILIX EN SILVERBLUE rpm-ostree override remove gnome-terminal gnome-terminal-nautilus…"
---
```
rpm-ostree override remove gnome-terminal gnome-terminal-nautilus
rpm-ostree install tilix tilix-nautilus
```
