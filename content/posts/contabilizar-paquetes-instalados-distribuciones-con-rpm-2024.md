---
title: "Contabilizar paquetes instalados (distribuciones con RPM)"
date: 2024-08-20T17:36:12-06:00
draft: true
tags: ["terminal"]
categories: ["guias"]
summary: "CONTABILIZAR PAQUETES INSTALADOS (DISTRIBUCIONES CON RPM) Contar cantidad de paquetes RPM instlados: shell rpm -qa |…"
---
Contar cantidad de paquetes RPM instlados:

```shell
rpm -qa | wc -l
```

Tambien se puede ocupar para buscar paquetes:

```shell
rpm -qa | grep "nano"
```
