# 📚 Debian Trixie 101

**Version:** 13 "Trixie" | **EOL:** 2030-06-30

**Arches:** ✅ amd64 ✅ arm64 ⚠️ i386 ⚠️ armel

**Install:**
```bash
wget https://cdimage.debian.org/debian-cd/current/amd64/bt-cd/debian-13.4.0-amd64-netinst.iso
dd if=*.iso of=/dev/sdX bs=4M
```

**Secure:**
```bash
apt install ufw fail2ban && ufw default deny incoming && ufw enable
```

**Links:** debian.org/releases/trixie/* | debian.org/security
