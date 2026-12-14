# Raven OS releases

Binary releases of **Raven OS**, a security-focused Debian 13 desktop for 64-bit (x86-64) PCs. This repository holds release downloads and notes only; no source code.

**Latest: [v0.3 "Nightfall"](../../releases/tag/v0.3)**

Raven OS is a security-focused desktop operating system built on **Debian 13**, for 64-bit (x86-64) PCs. It ships as a bootable/installable ISO with a curated set of security tool packs, custom theme and wallpapers, and the firmware needed for the reference laptop (HP Envy, Intel graphics + RTL8852BE Wi-Fi) baked in.

## Downloads

| Edition | File | Size | Notes |
|---|---|---|---|
| **Minimal** (one-click) | `raven-os-0.3-minimal-20261214-1711.iso` | ~897 MiB | Single file, easiest download |
| **Full** (split) | `raven-os-0.3-full.iso.part-00` + `raven-os-0.3-full.iso.part-01` | ~2.46 GiB total | GitHub limits assets to 2 GiB, so the full ISO is split in two. Rejoin before use (below). |

Also attached: `join.sh` (rejoin + verify helper) and `SHA256SUMS.txt`.

## Rejoin the full ISO

Download both parts (and optionally `join.sh`) into the same folder.

**Linux / macOS**
```
cat raven-os-0.3-full.iso.part-00 raven-os-0.3-full.iso.part-01 > raven-os-0.3-full-20261214-1704.iso
```
or just run `bash join.sh` (it joins and verifies).

**Windows (Command Prompt, same folder)**
```
copy /b raven-os-0.3-full.iso.part-00 + raven-os-0.3-full.iso.part-01 raven-os-0.3-full-20261214-1704.iso
```

## Verify (SHA-256)

```
29943e6d0a41e00b51aa4f22fd7e61aa78dd30ec5c058109007a5123499f3278  raven-os-0.3-full-20261214-1704.iso
00b0cd36ec1cbd05858ddd16cc11d6bbec76332bda1924bb2939fb8c4f508ce8  raven-os-0.3-minimal-20261214-1711.iso
```

Linux/macOS: `sha256sum raven-os-0.3-full-20261214-1704.iso` (macOS: `shasum -a 256`). Windows PowerShell: `Get-FileHash .\raven-os-0.3-full-20261214-1704.iso -Algorithm SHA256`. The result must match exactly.

## Flashing

Write the ISO to a USB stick (8 GB or larger) with **Rufus** (Windows, choose DD/ISO mode when asked), **balenaEtcher** (any OS), or `dd` on Linux, then boot from the USB. Writing an ISO erases the USB stick, so double-check the target device.

## Hardware compatibility

- **Runs on:** any 64-bit Intel/AMD (x86-64) PC: laptops, desktops, mini-PCs, all-in-ones.
- **Boot modes:** UEFI and legacy BIOS (both passed in emulated boot tests); Secure Boot supported via the Microsoft-signed shim, Debian-signed GRUB and signed kernel chain.
- **Rough minimum:** 64-bit CPU, 2 GB RAM (4 GB+ recommended for a smooth live desktop/installer), a few GB of disk to install.
- **Does NOT run on:** ARM devices (Raspberry Pi, Orange Pi, Apple Silicon, phones/tablets) or 32-bit-only machines. An ARM edition is not part of this release.

## Testing status (honest note)

Boot-tested in QEMU/OVMF emulation (8/8 boot modes) and package/manifest checks passed. It has not yet been confirmed on physical hardware, so treat this as a pre-release and use a spare machine or a live USB first.
