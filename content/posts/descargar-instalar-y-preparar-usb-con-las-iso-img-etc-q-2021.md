---
title: "Preparar un USB multiboot con Ventoy"
date: 2021-04-19T15:07:14-06:00
draft: false
tags: ["ventoy", "usb", "iso", "linux"]
categories: ["guias"]
summary: "Guía paso a paso para instalar Ventoy en una memoria USB y arrancar desde ella todas las ISO que quieras, sin formatear de nuevo cada vez."
---
Ventoy es una utilidad que te permite arrancar varias ISO desde un mismo USB: en lugar de formatear una memoria por cada sistema, copias los archivos y listo.

## Pasos

1. Descarga la última versión desde [github.com/ventoy/Ventoy/releases](https://github.com/ventoy/Ventoy/releases).
2. Descomprime el archivo.
3. Abre una terminal dentro de la carpeta descomprimida.
4. Ejecuta el script web:

```bash
sudo sh VentoyWeb.sh
```

5. Abre el navegador y entra a [http://127.0.0.1:24680](http://127.0.0.1:24680).
6. Selecciona tu USB.
7. Pulsa **Instalar**.
8. Cuando termine, cancela el proceso que sigue corriendo en la terminal con `Ctrl+C`.
9. Expulsa y vuelve a insertar el USB: ya puedes arrastrar las imágenes de los sistemas que quieras, siempre que haya espacio de almacenamiento.

**Nota:** procura que los archivos no tengan espacios en blanco en el nombre.

![Preparar un USB multiboot con Ventoy](/images/telegram/photo_39@19-04-2021_15-07-14.jpg)
