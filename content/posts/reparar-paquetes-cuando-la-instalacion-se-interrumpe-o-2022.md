---
title: "Reparar paquetes cuando la instalación se interrumpe o la batería de tu portátil se te"
date: 2022-04-26T18:02:45-06:00
draft: true
tags: ["arch"]
categories: ["guias"]
summary: "REPARAR PAQUETES CUANDO LA INSTALACIÓN SE INTERRUMPE O LA BATERÍA DE TU PORTÁTIL SE TE ACABA Cuando son paquetes…"
---
Cuando son paquetes locales:

```
sudo pacman -U --overwrite=/* nombre_del_paquete
```

Cuando son desde repositorios:

```
sudo pacman -S --overwrite=/* nombre_Del_paquete
```

Créditos: @KF_Art7
