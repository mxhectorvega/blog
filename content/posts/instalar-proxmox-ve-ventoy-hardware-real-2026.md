---
title: "Instalar Proxmox VE desde cero: Ventoy, la ISO y el hardware real"
date: 2026-12-29T17:00:00-06:00
draft: false
tags: ["proxmox", "ventoy", "virtualizacion", "usb", "homelab", "guia"]
categories: ["homelab"]
summary: "Guía paso a paso: preparar un USB con Ventoy, descargar y verificar la ISO de Proxmox VE, instalarlo en un equipo real y elegir bien el sistema de archivos."
---

Tengo un homelab con Proxmox desde hace años, pero cada vez que alguien me pide ayuda para montar el suyo empiezo por lo mismo: preparar el USB de arranque. Y ahí es donde se atora la mayoría, porque no saben que un solo USB con Ventoy sirve para todo. Esta es la guía que me hubiera gustado tener la primera vez.

Va de cero a Proxmox corriendo en hardware real, con los enlaces de descarga y las capturas para que se pueda seguir en la vida real, no en teoría.

## Qué necesitas

- Un USB de 8 GB para arriba (16 GB es cómodo: te caben varias ISO además de la de Proxmox). **Se va a borrar completo**, así que no traigas nada que quieras conservar.
- Un equipo donde instalar Proxmox: cualquier PC o servidor x86-64. Ten en cuenta que el disco donde lo instales también se borra.
- Una computadora para preparar el USB, con Windows o Linux.
- La ISO de Proxmox VE (abajo está el enlace).

## Ventoy: un USB, todas las ISO

Ventoy es una utilidad que convierte un USB en un arranque múltiple: en lugar de formatear una memoria por cada sistema, instalas Ventoy una vez y después solo **copias los archivos ISO** al USB. Cuando arrancas, Ventoy te muestra la lista y eliges cuál quieres.

Sus bondades concretas:

- No vuelves a formatear el USB. Cambias de versión borrando la ISO vieja y copiando la nueva.
- Sirve para Windows, Linux y utilidades de rescate en el mismo dispositivo.
- Respeta el espacio libre: el USB sigue siendo usable para guardar archivos.
- Soporta BIOS legacy y UEFI, incluido Secure Boot.

Lo uso desde 2021 y sigue siendo lo primero que preparo cuando llega hardware nuevo.

## Paso 1 — Descargar Ventoy

Descarga la última versión desde el repositorio oficial:

- Repositorio de versiones: [github.com/ventoy/Ventoy/releases](https://github.com/ventoy/Ventoy/releases)
- Página oficial: [ventoy.net/en/download.html](https://www.ventoy.net/en/download.html)

Elige el paquete según tu equipo:

- Windows: `ventoy-x.x.xx-windows.zip`
- Linux: `ventoy-x.x.xx-linux.tar.gz`

La versión actual es **Ventoy 1.1.19** (diciembre de 2026). Verifica el checksum antes de usarlo; estos son los de esa versión:

```text
08c5b2ffabcb81da89eb24fc3607842cb58ada3ee67579f16682208aef685b00  ventoy-1.1.19-windows.zip
7eaa775fc5ecaef75ee81b5f0e98c976560db8e1d4032190ea8d70144da1e4a9  ventoy-1.1.19-linux.tar.gz
```

En Linux, para comprobarlo:

```bash
sha256sum ventoy-1.1.19-linux.tar.gz
```

Si el hash no coincide, no lo uses: bájalo de nuevo.

## Paso 2 — Instalar Ventoy en el USB

Descomprime el paquete. Dentro viene la aplicación de instalación.

### En Windows (modo gráfico)

Ejecuta `Ventoy2Disk.exe`, elige tu USB en la lista y pulsa **Install**.

![Ventoy2Disk en Windows, con el USB seleccionado](/images/ventoy-proxmox/ventoy2disk.png)

Atención al detalle importante: revisa **Device** dos veces antes de dar clic. Si eliges el disco equivocado, lo borras. Confirma que sea el tamaño y la letra de tu USB, no tu disco del sistema.

Cuando termina, la ventana muestra el estado del USB ya con Ventoy:

![Ventoy2Disk después de instalar, mostrando el USB listo](/images/ventoy-proxmox/ventoy2disk-ok.png)

### En Linux (modo gráfico)

Descomprime el tar.gz y ejecuta el lanzador:

```bash
tar xzf ventoy-1.1.19-linux.tar.gz
cd ventoy-1.1.19
sudo sh Ventoy2Disk.sh    # modo consola
# o bien, la interfaz gráfica:
sudo ./VentoyGUI.x86_64
```

La versión gráfica en Linux se ve así:

![Interfaz gráfica de Ventoy en Linux](/images/ventoy-proxmox/ventoy-gui-linux.png)

Si prefieres el modo consola, `Ventoy2Disk.sh` te pide confirmación antes de escribir en el disco y te deja elegir el dispositivo con su nombre.

### Cómo queda el USB por dentro

Ventoy crea **dos particiones**:

![Layout de particiones del USB con Ventoy en modo MBR](/images/ventoy-proxmox/ventoy-layout.png)

- **Part 1 (grande):** es la partición principal, donde copias las ISO. Puede ser exFAT, NTFS, ext4 o XFS. En Windows conviene exFAT para pasar archivos grandes.
- **Part 2 (32 MB):** es la partición EFI que guarda el cargador de Ventoy y sirve para el arranque UEFI. No la toques.

Por eso, después de instalar Ventoy, expulsa y vuelve a insertar el USB: la partición grande aparece como una memoria normal y ahí es donde arrastras las ISO.

## Paso 3 — Descargar la ISO de Proxmox VE

La ISO oficial se baja desde:

- Descargas oficiales: [proxmox.com/en/downloads](https://www.proxmox.com/en/downloads)

La versión estable actual es **Proxmox VE 9.3-1** (noviembre de 2026), basada en Debian 13 «Trixie». El archivo pesa alrededor de 1.8 GB y se llama `proxmox-ve_9.3-1.iso`.

El SHA256 que publica el fabricante para esa ISO:

```text
cc4fc97b9ac3a5712ad5b665195753571923a18e11f5c2ebb113fdc29a50bd36  proxmox-ve_9.3-1.iso
```

Compruébalo igual que con Ventoy:

```bash
sha256sum proxmox-ve_9.3-1.iso
```

No te saltes este paso. Una ISO bajada a medias arranca mal y te hace perder una tarde.

## Paso 4 — Copiar la ISO al USB

Aquí está lo bonito de Ventoy: **no hay que «grabar» nada**. Con el USB insertado, copia el archivo `.iso` a la partición grande, como copiarías cualquier archivo.

```bash
cp proxmox-ve_9.3-1.iso /media/$USER/Ventoy/
```

Puedes copiar varias ISO a la vez (la de Proxmox, una de Ubuntu, una de rescate). Cuando arranques, Ventoy te las lista todas.

## Paso 5 — Arrancar desde el USB

Mete el USB en el equipo donde instalarás Proxmox y enciéndelo. Entra al menú de arranque:

- Suele ser **F12**, **F11**, **F9** o **Esc** (varía por marca; en el arranque se ve cuál es).
- En algunos equipos hay que entrar antes a la BIOS/UEFI y poner el USB primero en el orden de arranque.

Si tienes **Secure Boot** activo, no hay problema: Ventoy soporta arranque con Secure Boot desde la versión 1.1.14. La primera vez te pedirá inscribir su llave; sigue las pantallas.

Al arrancar del USB verás el menú de Ventoy con la lista de ISO. Elige la de Proxmox:

![Menú de arranque de Ventoy con la lista de ISO (modo BIOS)](/images/ventoy-proxmox/ventoy-menu-bios.png)

En equipos UEFI el menú se ve así:

![Menú de arranque de Ventoy en modo UEFI](/images/ventoy-proxmox/ventoy-menu-uefi.png)

Después de elegir la ISO, aparece el menú de arranque del propio instalador de Proxmox:

![Menú de arranque del ISO de Proxmox VE](/images/ventoy-proxmox/pve-boot-menu.png)

Elige **Install Proxmox VE (Graphical)** para el instalador con interfaz gráfica. Hay una versión en modo texto para servidores sin video, y una variante por consola serie para equipos headless.

## Paso 6 — El instalador de Proxmox

El asistente es corto. Estos son los pasos, en orden.

**1. Acepta la licencia (EULA).** Pulsa **I agree** para continuar.

**2. Elige el disco y el sistema de archivos.** Aquí está la decisión que más importa. Selecciona el disco donde se instalará Proxmox y pulsa **Options** para cambiar el sistema de archivos.

![Selección del disco de instalación y el botón Options](/images/ventoy-proxmox/pve-disco.png)

En el diálogo **Harddisk options** eliges el sistema de archivos (ext4 por defecto) y, si es ZFS, qué discos forman el arreglo. Lo detallo en la sección de abajo. Recuerda: **todo el disco seleccionado se borra**.

**3. Ubicación, zona horaria y teclado.** Pon tu país, tu zona horaria y el mapa de teclado correcto (para español, elige `Latin American` o `Spanish` según tu teclado).

![Selección de país, zona horaria y teclado](/images/ventoy-proxmox/pve-ubicacion.png)

**4. Contraseña de root y correo.** Esta contraseña es la del usuario `root` del sistema, la misma con la que entrarás a la interfaz web. Usa una fuerte y apunta el correo: ahí llegan las alertas del sistema.

![Contraseña de root y correo electrónico](/images/ventoy-proxmox/pve-password.png)

**5. Red.** Pon el nombre del host (por ejemplo `pve.mi-red.lan`), una IP fija para el servidor, la máscara, la puerta de enlace y el DNS. No dejes DHCP en un servidor: quieres que siempre tenga la misma IP.

![Configuración de red del host de Proxmox](/images/ventoy-proxmox/pve-red.png)

**6. Revisa el resumen.** Antes de instalar, el asistente te muestra todo lo que va a hacer. Léelo y pulsa **Install**.

![Resumen de la instalación](/images/ventoy-proxmox/pve-resumen.png)

La instalación corre sola y tarda unos minutos:

![Instalación de Proxmox en progreso](/images/ventoy-proxmox/pve-instalando.png)

Cuando termina, **quita el USB** y pulsa **Reboot**. El equipo arranca ya desde el disco con Proxmox instalado.

## Sistemas de archivos: cuál elegir

Proxmox corre sobre Debian, pero su instalador maneja el almacenamiento por ti y te deja escoger entre cuatro sistemas de archivos. La elección define si tienes redundancia, snapshots y checksums, o solo lo básico.

| Sistema | Redundancia que ofrece | Cuándo usarlo |
|---|---|---|
| **ext4** | Ninguna (necesita RAID por hardware) | Un solo disco, instalación simple. Es el default. |
| **XFS** | Ninguna (necesita RAID por hardware) | Igual que ext4, pero con XFS. Bueno para discos grandes. |
| **ZFS** | RAID0, RAID1, RAID10, RAIDZ-1/2/3 por software | Recomendado si tienes varios discos y no tienes controladora RAID. Trae snapshots, compresión y checksums. |
| **BTRFS** | RAID0, RAID1, RAID10 por software | Alternativa moderna, pero sigue marcado como *technology preview*. |

Con **ext4** y **XFS** el instalador monta LVM y crea los volúmenes `root`, `data` y `swap`. Es el camino directo para un disco único.

Con **ZFS** crea un pool llamado `rpool`. Como es RAID por software, es la opción natural para un homelab con dos discos o más sin controladora dedicada. **Regla dura: nunca pongas ZFS encima de un RAID por hardware.** La documentación oficial lo dice explícito: no está soportado y puede terminar en pérdida de datos. Si tu equipo trae tarjeta RAID, ponla en modo HBA (passthrough) o quédate en ext4.

Un detalle de ZFS: no crea swap, y quiere memoria. La cuenta que da Proxmox es **4 GB de RAM más 1 GB por cada TB de disco**. Para un homelab chico con 16 GB de RAM y un par de discos, sobra.

Mi recomendación general: **un solo disco → ext4** (simple y suficiente); **dos o más discos → ZFS con RAID1** (espejo, snapshots y auto-reparación por checksums).

## Primer arranque y acceso a la interfaz web

Ya con Proxmox instalado, desde otra computadora en la misma red abre el navegador en:

```text
https://<IP-del-servidor>:8006
```

Por ejemplo `https://192.0.2.50:8006`. Acepta la advertencia del certificado (es autofirmado) y verás la pantalla de acceso:

![Pantalla de acceso a la interfaz web de Proxmox VE](/images/ventoy-proxmox/pve-login.png)

Entra con usuario `root` y la contraseña que pusiste. Ya estás dentro del panel de administración.

Un ajuste que conviene hacer de una: Proxmox viene apuntando al repositorio *enterprise*, que pide suscripción. Para el repositorio gratuito, cambia los archivos en `/etc/apt/sources.list.d/` al canal `no-subscription` y actualiza:

```bash
apt update && apt full-upgrade
```

## Qué es Proxmox VE y qué puedes hacer

Proxmox Virtual Environment es un hypervisor de tipo 1 —corre directo sobre el hardware, no dentro de otro sistema— de código abierto y basado en Debian. Su gracia es que junta **dos tecnologías de virtualización** bajo una sola interfaz web:

- **KVM:** máquinas virtuales completas, para Windows, Linux, lo que sea.
- **LXC:** contenedores ligeros, para servicios Linux que no necesitan un kernel aparte. Arrancan en segundos y consumen una fracción de lo que consume una VM.

Sus bondades más útiles:

- **Interfaz web** para todo: crear VMs, contenedores, discos, redes, respaldos, usuarios.
- **Snapshots** de VMs y contenedores, para revertir un cambio en segundos.
- **Respaldos programados** con `vzdump`, a un almacenamiento local o por red.
- **Clustering:** varios nodos Proxmox en un solo panel (aunque en mi caso los tengo sueltos a propósito).
- **Migración en vivo** de VMs entre nodos.
- **Alta disponibilidad (HA)** y **Ceph** para almacenamiento distribuido, cuando el proyecto crece.
- **Todo por API y por consola**, sin depender de la GUI.

Ejemplos de lo que puedes montar en un solo equipo con Proxmox:

- Un servidor de archivos y medios (Jellyfin, Plex) en un contenedor.
- Un laboratorio de pruebas: levantas una VM, la rompes, la borras, y no pasa nada.
- Un router virtual (OPNsense, pfSense) para practicar redes.
- Home Assistant, DNS local (AdGuard, Unbound), respaldos, descargas.
- Máquinas con Windows para probar software sin ensuciar tu equipo principal.

Es el tipo de plataforma que empieza con una VM de prueba y termina siendo el corazón de la casa. El mío lo es desde hace años.

## Nota sobre las capturas

Las capturas de Proxmox son de la documentación oficial y pueden mostrar una versión anterior a la 9.3. El asistente de instalación es el mismo: los pasos y las pantallas no cambian entre versiones recientes.

## Ver también

- [Preparar un USB multiboot con Ventoy](/posts/descargar-instalar-y-preparar-usb-con-las-iso-img-etc-q-2021/) — la nota original donde empecé a usar Ventoy.
- [Todas tus ISO en un solo USB](/posts/para-que-tener-muchos-usb-si-puedo-tener-todas-las-iso-2021/) — por qué dejé de cargar una memoria por sistema.

## Fuentes

- Ventoy, guía de inicio y descargas: [ventoy.net/en/doc_start.html](https://www.ventoy.net/en/doc_start.html)
- Ventoy en Linux (interfaz gráfica): [ventoy.net/en/doc_linux_gui.html](https://www.ventoy.net/en/doc_linux_gui.html)
- Proxmox VE, descargas oficiales: [proxmox.com/en/downloads](https://www.proxmox.com/en/downloads)
- Proxmox VE, capítulo de instalación (sistemas de archivos y opciones avanzadas): [pve.proxmox.com/pve-docs/chapter-pve-installation.html](https://pve.proxmox.com/pve-docs/chapter-pve-installation.html)
- Proxmox VE, BTRFS: [pve.proxmox.com/wiki/BTRFS](https://pve.proxmox.com/wiki/BTRFS)
