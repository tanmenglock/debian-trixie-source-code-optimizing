# Debian Trixie 101

**v13 "Trixie" · EOL: 2030**

## Install

```bash
wget https://cdimage.debian.org/debian-cd/current/amd64/bt-cd/debian-13.4.0-amd64-netinst.iso
dd if=*.iso of=/dev/sdX bs=4M
```

## Secure

```bash
apt install ufw fail2ban && ufw default deny incoming && ufw enable
```

## Links

[Install](https://www.debian.org/releases/trixie/installmanual) · [Security](https://www.debian.org/security)

*2026-04-26*
