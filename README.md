# AMD BC-250 CachyOS Pacman Repository

Official pre-compiled rolling-release package repository for the **AMD BC-250 (Sony PS5 Oberon APU)** running **CachyOS Linux**.

---

## Quick Setup (Universal for Fish, Bash & Zsh)

Add the official repository to `/etc/pacman.conf`:

```bash
printf "\n[bc250-cockpit]\nSigLevel = Optional TrustAll\nServer = https://snk-b.github.io/bc250-packages/\$arch\n" | sudo tee -a /etc/pacman.conf
```

Synchronize package databases and install the desired package(s):

```bash
# BC-250 Cockpit Pro
sudo pacman -Sy --overwrite "*" bc250-cockpit-pro

# VDS Control (Decky Loader plugin for Sony DualSense & vDS Mango)
sudo pacman -Sy decky-vds-control
```

*(Note: `--overwrite "*"` ensures a clean migration if you previously installed via manual git clone).*

---

## Available Packages

| Package | Version | Description |
| :--- | :--- | :--- |
| **`bc250-cockpit-pro`** | **1.1.6-1** | Industrial-grade telemetry daemon, GDDR6 memory collector, standalone Web dashboard & native KDE Plasma 6 Cyber Widgets Suite. |
| **`decky-vds-control`** | **1.5.0-1** | Complete Sony DualSense & vDS Mango Control Center for Steam Game Mode (Decky Loader): top-bar battery, live speaker/mic/P2 auto-switch, HD-haptics, Steam-synced lightbar & KytyPS5 speaker sync. |

---

*Maintained by [Davidson Braga (Snk-B)](https://github.com/Snk-B).*
