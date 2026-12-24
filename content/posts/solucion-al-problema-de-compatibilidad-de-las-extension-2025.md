---
title: "Cómo arreglar la compatibilidad de extensiones en GNOME 48 y posteriores"
date: 2025-03-23T09:36:00-06:00
draft: false
tags: ["gnome", "linux", "extensiones", "gsettings"]
categories: ["guias"]
summary: "El truco de una sola línea para saltarte la validación de versión de las extensiones de GNOME cuando actualizas el escritorio."
---
## El aviso de "extensión no compatible"

Cada vez que GNOME sube de versión, las extensiones que usas a diario se quedan marcadas como incompatibles y el escritorio te las desactiva sin más. Muchas veces funcionan perfectamente, solo que el `metadata.json` no declara la versión nueva.

Si no quieres esperar a que el desarrollador actualice el manifiesto, puedes desactivar la validación de versión con un solo comando:

```bash
gsettings set org.gnome.shell disable-extension-version-validation true
```

Con eso GNOME deja de comprobar si la extensión declara soporte para tu versión y las carga igual. Si en algún momento quieres volver al comportamiento por defecto, basta con ponerlo en `false`:

```bash
gsettings set org.gnome.shell disable-extension-version-validation false
```

Ojo: úsalo con cabeza. Si una extensión realmente rompe algo, el fallo puede ser más difícil de rastrear porque ya no te avisa de la incompatibilidad.

*Actualizado (2026): el comando sigue siendo válido en GNOME 49 y 50; la clave `disable-extension-version-validation` no ha cambiado.*
