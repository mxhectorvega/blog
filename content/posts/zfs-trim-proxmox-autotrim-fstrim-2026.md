---
title: "TRIM con ZFS en Proxmox: autotrim, fstrim y el cron que no hace lo que crees"
date: 2026-12-23T21:28:00-06:00
draft: false
tags: ["proxmox", "zfs", "trim", "ssd", "linux", "homelab"]
categories: ["homelab"]
summary: "Qué es TRIM, por qué en ZFS no se usa discard y qué hacen en realidad autotrim, fstrim.timer y el cron de zfsutils-linux en los nodos."
---

Los SSD necesitan saber **qué bloques ya no se usan** para poder borrarlos de verdad. Si no lo saben, al rato el disco está lleno de bloques "válidos" que en realidad no guardan nada y escribir encima se vuelve lento (write amplification). La orden que le dice al SSD "este bloque ya no lo ocupo" se llama **TRIM** (ata *DATA SET MANAGEMENT*).

En un disco con ext4 se monta con `discard` o se corre `fstrim` seguido. En **ZFS** la cosa cambia, y ahí es donde me encontré con varias piezas que hacen cosas distintas y ninguna hace lo que uno cree.

## Lo que hay montado en los nodos (medido)

```
alpha    Barracuda (2x8 TB SMR, espejo)   autotrim: off
bravo    Seagate   (2x1 TB CMR, espejo)   autotrim: off
charlie  sin pools ZFS
delta    sin pools ZFS

Los 4 nodos: fstrim.timer = enabled
Los 4 nodos: /etc/cron.d/zfsutils-linux -> /usr/lib/zfs-linux/trim  (semanal, domingo 00:24)
```

Y el detalle importante: el SSD de cada nodo (Acer SA100 de 240 GB en `alpha`, los Kingston A400 de 240/480 GB en los demás) es donde viven el sistema y el `local-lvm` (LVM-thin) de los contenedores y VMs. Los pools ZFS de `alpha` y `bravo` están sobre **discos mecánicos** (Seagate ST8000DM004 SMR y ST1000DM003 CMR): ahí TRIM no aplica, `zpool trim` fallaría o no haría nada.

## Las tres piezas y qué hace cada una

**1. `autotrim=on` (propiedad de ZFS).** Es la forma nativa de ZFS de mandar TRIM conforme se liberan bloques. Se activa por pool:

```bash
zpool set autotrim=on Barracuda
zpool get autotrim Barracuda
```

Está **apagado** en mis pools. No es descuido: `autotrim` generaba (históricamente) picos de latencia y una lluvia de comandos TRIM; para un pool de discos duros no tiene sentido. Si el pool fuera todo SSD, sí lo pensaría.

**2. `zpool trim <pool>` (manual).** Dispara un TRIM explícito de todo el pool. Útil en SSD, y se puede programar. En discos HDD no aplica. Se consulta el progreso con `zpool status`.

**3. `fstrim.timer` (systemd).** Es la unidad de systemd que corre `fstrim` semanalmente sobre los **sistemas de archivos montados que lo soportan**. Ahí están los SSD de sistema: la raíz ext4 y, si aplica, los volúmenes LVM. `fstrim` consulta al filesystem; ZFS **no implementa FITRIM de la misma forma**, así que el pool ZFS no entra por esta vía (para ZFS es `zpool trim`/`autotrim`).

```bash
systemctl list-timers fstrim.timer
journalctl -u fstrim.service --since '2 weeks ago'
```

**4. El cron de `zfsutils-linux` (la pieza que menos se espera).** En Debian/Proxmox `/etc/cron.d/zfsutils-linux` corre `/usr/lib/zfs-linux/trim` los domingos. Ese script **no hace `zpool trim` a todo**:

- si el pool tiene `org.debian:periodic-trim=disable` → nada;
- si tiene `enable` → `zpool trim`;
- si está en `auto` (default) → **solo hace trim si el pool es exclusivamente NVMe** (`pool_is_nvme_only`).

Nuestros pools son espejos SATA de 8 TB y 1 TB → con `auto` el script se queda callado. Y así debe ser: TRIM en discos mecánicos no existe.

## Qué hacía antes y qué hice

Antes de esta revisión tenía la duda de "¿le falta TRIM al SSD?". Respuesta medida:

- El SDD de sistema sí se beneficia del `fstrim.timer` semanal que ya estaba activo en los cuatro nodos.
- Los pools ZFS (Barracuda/Seagate) están sobre HDD: no necesitan TRIM y `autotrim` está apagado a propósito.
- `db-data`/LXC: los discos de los CT son volúmenes LVM-thin sobre el SSD (`local-lvm`); `fstrim` sobre la raíz y los volúmenes montados del host cubre lo que corresponde. Si algún día quiero forzarlo:

```bash
sudo fstrim -v /            # raíz ext4
sudo fstrim -av             # todos los FS que lo soportan
```

## Cuándo activar `autotrim` y cuándo no

**Actívalo si:**

- Tu pool es todo SSD (SATA o NVMe) y quieres que ZFS se encargue solo.
- Escribes y borras mucho y has notado caída de rendimiento sostenida.

**Déjalo apagado si:**

- El pool es de discos duros (caso de los dos pools míos). No hay nada que recortar.
- Prefieres controlar cuándo se hace el TRIM: mejor `zpool trim` programado o `fstrim.timer` sobre el FS que corresponda.
- El SSD es viejo o barato y no quieres ráfagas de comandos TRIM: un `fstrim` semanal suave es más predecible.

**Nota:** en ZFS no existe la opción de montaje `discard` como en ext4 — si la pones en `zfs` no la va a aceptar; la vía es `autotrim` o `zpool trim`. En ext4 sí: `discard` (síncrono, penaliza) o `discard=async` (kernel reciente) o simplemente `fstrim.timer`.

## El estado real de la flota

```
Pools: Barracuda 7.01T / 7.27T (96%)   ONLINE   scrub 13-dic  repaired 0B
       Seagate  370G  / 928G  (34%)    ONLINE
autotrim: off (los dos)  —  config intencional
fstrim.timer: enabled en alpha, bravo, charlie, delta
```

Si algún día muevo Barracuda a SSD o hago un pool NVMe, ahí sí reviso `autotrim` y el cron. Por ahora, lo honesto es: **los SSD del sistema tienen su fstrim semanal y los pools de datos son mecánicos, así que TRIM no es un pendiente**; y cualquier receta que diga "pon `discard` en tu pool ZFS" está mal por donde se le vea.

*Actualizado (2026): medición hecha en vivo en los cuatro nodos (autotrim, fstrim.timer, cron de zfsutils-linux y estado de los pools).*
