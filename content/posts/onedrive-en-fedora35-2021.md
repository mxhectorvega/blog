---
title: "ONEDRIVE en fedora35"
date: 2021-10-24T20:49:11-06:00
draft: true
tags: ["arch", "fedora", "terminal"]
categories: ["guias"]
summary: "OneDrive en Fedora35 Introducción: este paquete esta disponible de manera oficial únicamente CLI (desde la shell),…"
---
Introducción: este paquete esta disponible de manera oficial únicamente CLI (desde la shell), que descarga, sincroniza y actualiza locamente solo una cuenta OneDrive.

● Instalamos el paquete:

```
su -c 'dnf install onedrive'
```

● Iniciar OneDrive:

```
onedrive
```

● Sincronizar todo:

```
onedrive --synchronize
```

● Sincronizar después de un cambio de los archivos:

```
onedrive --synchronize --resync
```

● También puede sincronizar automáticamente :

```
systemctl --user enable onedrive 
systemctl --user start onedrive
```

**NOTA:** en caso de que fallara la sincronización puede usar lo siguiente para solucionarlo:

```
systemctl --user stop onedrive
onedrive --synchronize --resync 
systemctl --user start onedrive
onedrive --logout
```

![ONEDRIVE en fedora35](/images/telegram/photo_107@24-10-2021_20-49-11.jpg)
