# Corne Wireless Keyboard Project

## Project Overview

This is a ZMK firmware configuration repository for a Corne wireless split ergonomic keyboard. The project uses GitHub Actions to automatically build firmware binaries that can be flashed to the keyboard hardware.

## Hardware Specifications

- **Keyboard:** Corne (Crkbd) - 42-key split ergonomic keyboard
- **Microcontroller:** Nice!Nano v2 (nRF52840-based)
- **Connectivity:** Bluetooth wireless
- **Optional Features:**
  - RGB underglow LED strips (currently disabled)
  - OLED displays (currently disabled)

### Clone Hardware Support
- **SuperMini/ProMicro nRF52840 clones:** External power control enabled via P0.13 VCC pin

## Firmware Stack

- **Framework:** ZMK (Zephyr Mechanical Keyboard) Firmware
- **OS:** Zephyr RTOS
- **Language:** C with Device Tree configuration
- **ZMK Source:** https://github.com/zmkfirmware/zmk (main branch)

## Repository Structure

```
/home/user/corne-wireless/
├── README.md              # Project documentation
├── build.yaml             # Build matrix for GitHub Actions
├── .github/workflows/
│   └── build.yml         # CI/CD workflow for firmware builds
└── config/
    ├── corne.keymap      # Keyboard layout and key bindings (Device Tree)
    ├── corne.conf        # ZMK configuration options
    └── west.yml          # Zephyr manifest for dependencies
```

## Key Configuration Files

### corne.keymap
Defines the keyboard layout across 4 layers:

- **Layer 0 (Default):** QWERTY layout with mod-tap behaviors
- **Layer 1 (Lower):** Numbers, brackets, navigation arrows
- **Layer 2 (Raise):** Special symbols and additional navigation
- **Layer 3 (Special):** Function keys (F1-F12), Bluetooth controls, bootloader access

**Important Behaviors:**
- Mod-tap keys for shifted symbols
- Layer toggles and momentary layer access
- Bluetooth device selection (supports up to 5 paired devices)
- Backlight controls (BT_CLR, BL_TOG)

### corne.conf
ZMK feature configuration:

- Sleep mode: Enabled (30-minute idle timeout)
- External power control: Enabled for nRF52840 clones
- RGB underglow: Disabled by default
- OLED display: Disabled by default

## Build System

### GitHub Actions
- **Trigger:** Push to repository or manual workflow dispatch
- **Builder:** Uses ZMK's Docker container with west build system
- **Output:** Firmware binaries (.uf2 files) for left/right halves and settings reset
- **Boards Built:** nice_nano_v2
- **Shields Built:** corne_left, corne_right, settings_reset

### Local Development
Use the ZMK toolchain with west:
```bash
west build -b nice_nano_v2 -- -DSHIELD=corne_left
west build -b nice_nano_v2 -- -DSHIELD=corne_right
```

## Bluetooth Features

- **Multiple device pairing:** Up to 5 Bluetooth devices
- **Device switching:** Via Layer 3 keybindings (BT_SEL 0-4)
- **Clear pairing:** BT_CLR on Layer 3
- **Power management:** Automatic sleep after 30 minutes idle

## Development Guidelines

### Modifying Keymaps
1. Edit `config/corne.keymap` using Device Tree syntax
2. Use ZMK behavior bindings (e.g., `&kp`, `&mo`, `&lt`)
3. Test changes by pushing to trigger GitHub Actions build
4. Flash generated .uf2 files to keyboard

### Enabling Optional Features
Edit `config/corne.conf`:
- **RGB Underglow:** Set `CONFIG_ZMK_RGB_UNDERGLOW=y`
- **OLED Display:** Set `CONFIG_ZMK_DISPLAY=y`
- **Adjust sleep timeout:** Modify `CONFIG_ZMK_IDLE_SLEEP_TIMEOUT`

### Commit Conventions
Recent commits follow descriptive patterns:
- Feature additions: "Enable [feature] for [hardware]"
- Configuration updates: "Updated corne.keymap"
- Build changes: "Update build.yaml"

## Common Tasks

### Building Firmware
Push changes to GitHub - Actions will automatically build firmware binaries.

### Flashing Firmware
1. Download .uf2 files from GitHub Actions artifacts
2. Connect keyboard half via USB
3. Double-tap reset button to enter bootloader mode
4. Copy .uf2 file to mounted drive
5. Repeat for other half

### Resetting Settings
Flash the `settings_reset.uf2` to clear all stored settings (useful for Bluetooth pairing issues).

## References

- ZMK Documentation: https://zmk.dev/
- Corne Keyboard: https://github.com/foostan/crkbd
- Nice!Nano: https://nicekeyboards.com/nice-nano/
- ZMK Keycodes: https://zmk.dev/docs/codes

## Current Branch
Working on: `claude/clarify-description-011CUKPDAFXfRqoEEeytfwQr`

## Notes for AI Assistance

When helping with this project:
- Always test keymap syntax against ZMK documentation
- Consider power consumption when enabling features (RGB, OLED)
- Remember this is wireless - battery life matters
- Respect the Device Tree syntax for .keymap files
- Use proper ZMK behavior bindings (documented at zmk.dev)
- Build both left and right shields when making configuration changes
