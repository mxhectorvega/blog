---
title: "Fix AnyDesk en swaywm o GNOME Wayland"
date: 2022-01-07T01:29:31-06:00
draft: true
tags: ["terminal", "gnome", "wayland"]
categories: ["guias"]
summary: "Fix AnyDesk en SwayWM o Gnome Wayland En caso de usar gnome wayland: sudo vim /etc/gdm/custom.conf agregar después…"
---
En caso de usar gnome wayland:

```
sudo vim /etc/gdm/custom.conf
```

agregar después de la **[daemon]**

```
AutomaticLoginEnable=true
AutomaticLogin=$USERNAME
```

En caso de usar sway puro:

```
nano ~/bash_profile

[daemon]
AutomaticLoginEnable=true
AutomaticLogin=$USERNAME
```
