<div align="center">

# hp-rgb-lighting

**Standalone Linux Kernel Companion Driver for HP OMEN & Victus RGB Lighting**

*Lightweight kernel companion exposing zoned keyboard backlights, chassis lightbars, brightness sync, and Windows-key lock without conflicting with in-tree `hp-wmi`.*

[![Release](https://img.shields.io/github/v/release/omenspace/hp-rgb-lighting?style=flat-square&color=e11d48)](https://github.com/omenspace/hp-rgb-lighting/releases)
[![License: GPL-2.0](https://img.shields.io/badge/License-GPL--2.0--or--later-10b981?style=flat-square)](LICENSE)

</div>

---

## Overview

`hp-rgb-lighting` does not bind to the HP WMI GUID owned by `hp-wmi`, so it runs safely alongside both stock mainline kernels (including Linux 7.0+) and `omenspace/hp-wmi-extended`. It is the standalone equivalent of `hp-omen-extra` shipped in **[OMEN Space](https://github.com/omenspace/omen-space)**.

| Feature | Interface | Notes |
| :--- | :--- | :--- |
| **Keyboard RGB (`led-class-multicolor`)** | `/sys/class/leds/hp::kbd_zoned_backlight-{left,center,right,wasd}` or `/sys/class/leds/hp::kbd_backlight` | Batched WMI flushes (`12 ms` coalescing), DMI/board gated, suspend/resume restore. |
| **Chassis Lightbar** | `/sys/class/leds/hp::lightbar-{0..3}` | Multicolor lightbar zones on supported OMEN & Victus laptops. |
| **Desktop Brightness Slider Sync** | `/sys/class/leds/omen::kbd_backlight` | Syncs KDE/GNOME keyboard backlight sliders cleanly. |
| **Windows Key Lock** | `/sys/devices/platform/hp-rgb-lighting/win_lock` | Read/write Gaming Mode lock (`1` = locked, `0` = unlocked) where supported. |

---

## Installation

### 1. Quick Install (All Major Distros)

`setup.sh` detects your distribution (`apt`, `dnf`, `pacman`, `zypper`, `xbps`, `gentoo`), installs kernel headers, registers DKMS, and handles Secure Boot MOK signing automatically:

```bash
git clone https://github.com/omenspace/hp-rgb-lighting.git
cd hp-rgb-lighting
sudo ./setup.sh
```

To uninstall:

```bash
sudo ./setup.sh uninstall
```

### 2. Arch Linux (`makepkg`)

```bash
git clone https://github.com/omenspace/hp-rgb-lighting.git
cd hp-rgb-lighting
makepkg -si
```

### 3. NixOS (Flakes)

```nix
{
  inputs.hp-rgb-lighting.url = "github:omenspace/hp-rgb-lighting";
}
```

Enable `hardware.hp-rgb-lighting.enable = true;` in your NixOS configuration.

---

## Usage Examples

```bash
# List registered OMEN / HP LED devices
ls -la /sys/class/leds/ | grep -E 'hp::|omen::'

# Set RGB color on a 4-zone keyboard (e.g. WASD zone to red)
echo "255 0 0" | sudo tee /sys/class/leds/hp::kbd_zoned_backlight-wasd/multi_intensity
echo 255 | sudo tee /sys/class/leds/hp::kbd_zoned_backlight-wasd/brightness

# Toggle Windows-key lock (Gaming Mode)
cat /sys/devices/platform/hp-rgb-lighting/win_lock
echo 1 | sudo tee /sys/devices/platform/hp-rgb-lighting/win_lock
```

---

## License & Credits

- Distributed under **GPL-2.0-or-later** ([LICENSE](LICENSE)).
- Maintained under the **[OMEN Space](https://github.com/omenspace)** organization.
- Documentation translations: **[documentation/README.md](documentation/README.md)**.
