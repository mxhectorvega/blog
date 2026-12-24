---
title: "CRON y corntab"
date: 2022-12-30T17:21:47-06:00
draft: true
tags: ["arch", "redes"]
categories: ["guias"]
summary: "CRON Y CORNTAB La herramienta o utilidad cron (paquete cronie) es un administrador regular de procesos en segundo…"
---
La herramienta o utilidad cron **(paquete** **cronie**) es un administrador regular de procesos en segundo plano (demonio) que ejecuta procesos o guiones a intervalos regulares (por ejemplo, cada minuto, día, semana o mes). Los procesos que deben ejecutarse y la hora a la que deben hacerlo se especifican en el archivo crontab

Active el demonio para que se ejecute siempre en segundo plano:

```
sudo systemctl enable --now  cronie
```

Puede agregar tareas editando el archivo /etc/crontab para ejecutar con tenedores podman en el arranque del sistema:

```
@reboot root /usr/bin/podman start mi-contenedor
```

Tambien puede usarse para ejecutar tareas recurrentes como que el servcio DNS actualice mi IP publica:

```
crontab -e

*/5 * * * * ~/duckdns/duck.sh >/dev/null 2>&1
```

(en este caso ejecuta un archivo cada 5 minutos).

**Nota:** por defecto el editor es: "vi", pero puede cambiarlo usando

```
sudo ln -s /usr/bin/vim /usr/bin/vi
```

o en su defecto:

```
sudo EDITOR=nano crontab -e
```

**Fuente:** [wiki.archlinux.org/title/Cron](wiki.archlinux.org/title/Cron)

![CRON y corntab](/images/telegram/photo_201@30-12-2022_17-21-47.jpg)
