# Pharaoh OS

A privacy-first desktop Linux build focused on gaming and communications — a custom **Flutter/Wayland shell** layered on a minimal Ubuntu rootfs, packaged as a live ISO that autologins into the desktop.

## Highlights
- **Custom Flutter shell** — dark theme, deep-purple accents, taskbar + launcher/search
- **Built-in apps** — PharaohSearch (tracker-blocking browser), terminal, Discord, Steam, and an app store (APT + Flatpak)
- **Security-first defaults** — nftables firewall presets, Firejail sandboxing, AppArmor profiles
- **Live-session ready** — boots straight into the desktop, NetworkManager on by default
- **Multi-target ISO tooling** — BIOS + UEFI images, testable in QEMU/VirtualBox

## Build (Ubuntu 22.04+ host)
```bash
sudo make deps
sudo make rootfs
sudo make overlay
sudo make shell
sudo make flatpaks
sudo make iso-bios   # or: make iso-uefi
make run-qemu        # quick validation
```

📁 The full OS tree — Flutter shell, overlay, firewall GUI, build scripts and docs — currently lives on the [**project branch**](https://github.com/cryptopeanutbutter/pharaoh-os/tree/codex/generate-complete-pharaoh-os-repository/pharaoh-os).

> Early/experimental — the Flutter shell wants GPU acceleration; some apps ship as Flatpaks that finish downloading on first launch.
