# Debian 13 "Trixie"

> Lightweight · Secure · Production-ready

## Overview

| Version | 13 "Trixie" |
|:--------|:------------|
| Release | 2025-08-09 |
| EOL | 2030-06-30 |
| Optimized | 52% smaller |

## Architectures

`amd64 ✅` `arm64 ✅` `i386 ⚠️` `armel ⚠️`

## Install

```bash
wget https://cdimage.debian.org/debian-cd/current/amd64/bt-cd/debian-13.4.0-amd64-netinst.iso
dd if=debian-13.4.0-amd64-netinst.iso of=/dev/sdX bs=4M
```

## Secure Deploy

```bash
apt update && apt install -y ufw fail2ban unattended-upgrades
ufw default deny incoming && ufw allow ssh && ufw enable
```

## Resources

- Install: https://www.debian.org/releases/trixie/installmanual
- Security: https://www.debian.org/security
- Notes: https://www.debian.org/releases/trixie/releasenotes

## GitHub

https://github.com/tanmenglock/debian-trixie-source-code-optimizing

*MLT v3.0 • 2026-04-26*
