---
title: "Optimización eficiente para ZRAM en Arch Linux 2025"
date: 2025-05-10T10:32:26-06:00
draft: true
tags: ["arch", "terminal", "virtualizacion"]
categories: ["guias"]
summary: "OPTIMIZACIÓN EFICIENTE PARA ZRAM EN ARCHLINUX 2025 Desactiva ZRAM antes de aplicar cambios shell sudo swapoff…"
---
# Desactiva ZRAM antes de aplicar cambios

```shell
sudo swapoff /dev/zram0
```

# Ajusta la configuración de ZRAM

```shell
sudo tee /etc/systemd/zram-generator.conf <<EOF
[zram0]
zram-size = ram / 3
compression-algorithm = zstd
EOF
```

# Reinicia el servicio de ZRAM para aplicar cambios

```shell
sudo systemctl restart systemd-zram-setup@zram0.service
```

# Aumenta la prioridad de ZRAM para incentivar su uso

```shell
sudo swapon --priority 32767 /dev/zram0
```

# Ajusta swappiness para que el sistema use ZRAM más activamente

```shell
echo 100 | sudo tee /proc/sys/vm/swappiness
```

# Reduce la caché de páginas en RAM para liberar espacio

```shell
echo 50 | sudo tee /proc/sys/vm/vfs_cache_pressure
```

# Verifica los cambios

```shell
cat /proc/swaps && free -h
```

# Simula una carga de memoria intensa para comprobar el uso de ZRAM

```
stress-ng --vm 2 --vm-bytes 2G --timeout 20s
```
