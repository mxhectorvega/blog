---
title: "Identificar ventanas Sway es como el wmclass de Xorg xd"
date: 2022-01-07T01:36:09-06:00
draft: true
tags: ["terminal", "wayland", "x11"]
categories: ["guias"]
summary: "Identificar ventanas sway es como el WM_CLASS de xorg xD SWAY: shell swaymsg -t get_tree | grep 'app_id\\|class' |…"
---
SWAY:

```shell
swaymsg -t get_tree | grep 'app_id\|class' | uniq
```

HYPRLAND:

```shell
hyprctl clients | grep 'app_id\|class' | uniq
```
