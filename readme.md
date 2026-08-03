# OPUIX Build Guide

This guide explains how to build the OPUIX kernel, initramfs, and bootable UEFI ISO.

## Requirements

Install the required packages:

### Ubuntu / Debian

```bash
sudo apt update

sudo apt install \
    build-essential \
    gcc \
    make \
    bc \
    bison \
    flex \
    libssl-dev \
    libelf-dev \
    grub-efi-amd64-bin \
    grub-pc-bin \
    grub-common \
    xorriso \
    mtools \
    cpio \
    gzip \
    qemu-system-x86 \
    ovmf
```

---

## Project Layout

```
OPUIX/
├── kernel/
├── busybox/
├── build/
│   └── amd64/
│       ├── bzImage
│       ├── initramfs/
│       ├── initramfs.cpio.gz
│       └── uefi/
```

---

# 1. Build the Linux kernel

Configure the kernel:

```bash
make menuconfig
```

Build it:

```bash
make -j$(nproc)
```

The kernel image will be:

```
arch/x86/boot/bzImage
```

Copy it:

```bash
cp arch/x86/boot/bzImage \
    ~/OPUIX/build/amd64/bzImage
```

---

# 2. Build BusyBox

Configure BusyBox:

```bash
make menuconfig
```

Recommended:

```
Settings  --->
    [*] Build static binary (no shared libs)
```

Compile:

```bash
make -j$(nproc)
make CONFIG_PREFIX=~/OPUIX/build/amd64/initramfs install
```

---

# 3. Build the initramfs

From the initramfs directory:

```bash
cd ~/OPUIX/build/amd64/initramfs
```

Create the archive:

```bash
find . -print0 \
| cpio --null -o -H newc \
| gzip -9 \
> ../initramfs.cpio.gz
```

---

# 4. Copy the initramfs into the ISO tree

```bash
cp \
~/OPUIX/build/amd64/initramfs.cpio.gz \
~/OPUIX/build/amd64/uefi/boot/initramfs.cpio.gz
```

---

# 5. Copy the kernel

```bash
cp \
~/OPUIX/build/amd64/bzImage \
~/OPUIX/build/amd64/uefi/boot/bzImage
```

---

# 6. Build the ISO

```bash
cd ~/OPUIX/build/amd64

grub-mkrescue \
    -o opuix-amd64-uefi.iso \
    uefi
```

---

# 7. Boot with QEMU

Copy a writable UEFI variable store:

```bash
cp \
/usr/share/OVMF/OVMF_VARS_4M.fd \
OVMF_VARS.fd
```

Run:

```bash
qemu-system-x86_64 \
    -machine q35 \
    -m 512M \
    -drive if=pflash,format=raw,readonly=on,file=/usr/share/OVMF/OVMF_CODE_4M.fd \
    -drive if=pflash,format=raw,file=OVMF_VARS.fd \
    -cdrom opuix-amd64-uefi.iso
```

---

# Rebuilding

After changing files inside `initramfs/`:

```bash
cd ~/OPUIX/build/amd64/initramfs

find . -print0 \
| cpio --null -o -H newc \
| gzip -9 \
> ../initramfs.cpio.gz
```

Copy the updated archive:

```bash
cp \
../initramfs.cpio.gz \
../uefi/boot/initramfs.cpio.gz
```

Recreate the ISO:

```bash
cd ..

grub-mkrescue \
    -o opuix-amd64-uefi.iso \
    uefi
```

---

# Login

```
Username: root
Password: (press Enter)
```

The default shell is:

```
/bin/sh
```

---

# Troubleshooting

If login reports:

```
can't execute '/bin/bash'
```

ensure `/etc/passwd` contains:

```text
root::0:0:root:/root:/bin/sh
```

If changes do not appear after booting, remember to:

1. Rebuild `initramfs.cpio.gz`
2. Copy it into `uefi/boot/`
3. Recreate the ISO

Otherwise, the ISO will continue using the previous initramfs.
