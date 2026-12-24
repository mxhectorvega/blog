---
title: "Ajustar la resolución en Android-x86 y PrimeOS"
date: 2020-10-04T23:49:12-06:00
draft: false
tags: ["android x86", "primeos", "grub", "resolucion"]
categories: ["guias"]
summary: "Editar el menú de GRUB desde el modo debug para que el sistema pregunte la resolución al arrancar."
---
## El problema

Después de instalar Android-x86 o PrimeOS la resolución puede quedar mal. La solución clásica es editar el menú de GRUB desde el propio sistema.

## Paso a paso

1. Inicia Android-x86 (o PrimeOS).
2. Entra en **Debug Mode**.
3. Cuando aparezca el cursor, escribe:

```bash
cd
cd /mnt/grub
```

4. Comprueba que el archivo `menu.lst` está ahí:

```bash
ls -la
```

5. Edítalo:

```bash
vi menu.lst
```

6. Dentro de vi:
   - `a` para entrar en modo edición.
   - `ZZ` (Shift+Z dos veces) para guardar y salir.
   - `:q!` para salir sin guardar.

7. Añade `vga=ask` al final de la línea del kernel (en su caso, la línea 7):

```
vga=ask
```

8. Reinicia:

```bash
reboot -f
```

## Resultado

Al arrancar, el sistema te preguntará con qué resolución quieres iniciar. Por ejemplo, `38F`.

*Nota (2026): el parámetro `vga=` es antiguo y puede no funcionar en kernels modernos; si no aparece el menú de resoluciones, revisa las alternativas de tu versión (por ejemplo `video=` o la configuración de GRUB).*
