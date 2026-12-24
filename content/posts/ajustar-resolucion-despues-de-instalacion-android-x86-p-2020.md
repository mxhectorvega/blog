---
title: "Ajustar resolución después de instalación Android x86 (prime OS)"
date: 2020-10-04T23:49:12-06:00
draft: true
tags: ["arch", "android"]
categories: ["guias"]
summary: "AJUSTAR RESOLUCIÓN DESPUÉS DE INSTALACIÓN ANDROID X86 (PRIME OS) 1. Iniciar androidx86 2. Entrar en modo DEBUG MODE…"
---
1. Iniciar androidx86
2. Entrar en modo DEBUG MODE
3. Escribir cuando ya salga el cursor:

```
cd
cd /mnt/grub
```

4. Revisar si esta el archivo menu.lst

```
ls -la
```

5. editar el archivo menu.lst

```
vi menu.lts
```

6. Comandos para edicion:

```
a (editar)
```

Shift+Z (guardar cambios)

Ctrl+Z (salir del editor)

7. editar la linea numero 7 agregando:

```
vga=ask
```

8. Reiniciar:

```
reboot -f
```

Nota: al arrancar el sistema siempre preguntara con que resolución desea, usted podrá poder ejemplo:
`38F`
