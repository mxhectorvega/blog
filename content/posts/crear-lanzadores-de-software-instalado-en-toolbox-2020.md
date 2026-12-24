---
title: "Crear lanzadores de software instalado en toolbox"
date: 2020-11-30T03:25:48-06:00
draft: true
tags: ["arch", "terminal"]
categories: ["guias"]
summary: "CREAR LANZADORES DE SOFTWARE INSTALADO EN TOOLBOX cd /var/home/tu_usuaio/.local/share nano…"
---
```
cd /var/home/tu_usuaio/.local/share
nano nombre_del_lanzador_.desktop
```

Contenido del archivo ejemplo:

```
[Desktop Entry]
Name=st
Comment=Use the command line
Exec=toolbox run st -e tmux
Icon=Terminal
Type=Application
```

**NOTA:** lo importante es colocar al principio toolbox run
