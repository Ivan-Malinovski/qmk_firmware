# CLAUDE.md — JeffOwOSun/qmk_firmware (sofle-procyon branch)

Project knowledge for agents working on the Procyon Sofle 4×6 firmware.

## Hardware

- **PCB**: Lucky Studio / Meetlab Sofle 4×6 (column-staggered split, 5×6 + 2 thumb keys per half, 58 keys total)
- **MCU**: RP2040 on each half, USB-C interconnect (no TRRS), right half is USB master
- **Trackpad**: Procyon 57×80 mm — Microchip mXT336UD maXTouch digitizer over I²C
- **Encoder**: EC11 on left half only
- **LEDs**: WS2812, 29 per side
- **Switches**: MX hot-swap

Pin summary:

| Signal | Pin |
|---|---|
| I²C SDA | GP2 |
| I²C SCL | GP3 |
| Touchpad motion /CHG | GP11 (active-low) |
| Split handedness | GP29 |
| Serial TX (split) | GP0 |
| Serial RX (split) | GP1 |

Required define in `config.h`: `PROCYON_57_80` (selects the Procyon sensor tuning constants from `drivers/sensors/procyon.h`).

## Firmware source

- **Repo**: https://github.com/JeffOwOSun/qmk_firmware
- **Branch**: `sofle-procyon`
- **QMK path**: `keyboards/lucky_studio/sofle_4x6/`
- **Keymap path**: `keyboards/lucky_studio/sofle_4x6/keymaps/default/`
- **Why this fork**: the maXTouch digitizer driver (`drivers/sensors/maxtouch.c`, George Norton) is **not** in upstream qmk/qmk_firmware. The JeffOwOSun fork is based on george-norton's `multitouch_experiment` branch.

## Build environment (Windows + WSL Ubuntu)

**Native Linux compile inside WSL Ubuntu** is the working path.

### Setup (one-time)

```bash
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y \
    git python3 python3-pip python3-venv \
    gcc-arm-none-eabi binutils-arm-none-eabi libnewlib-arm-none-eabi \
    make unzip
python3 -m pip install --break-system-packages qmk
```

### Working tree

- **WSL Linux path**: `/home/ivan/qmk_work/jeffowosun-qmk/` — canonical build tree
- **From Windows Explorer**: `\\wsl$\Ubuntu\home\ivan\qmk_work\jeffowosun-qmk\`

### Compile

```bash
cd ~/qmk_work/jeffowosun-qmk
qmk compile -kb lucky_studio/sofle_4x6 -km default
# → lucky_studio_sofle_4x6_default.uf2  (151 KB, valid)
```

Clean build takes ~19 s; incremental ~3–4 s.

## Bootloader entry

In order from easiest to most invasive:

1. **Bootmagic** (no buttons needed): unplug USB-C from right half, hold top-left key (ESC) on right half, plug back in while holding, hold 2 s then release.
2. **RP2040 BOOTSEL + RESET trick**: hold BOOTSEL, double-click RESET, release BOOTSEL. Forces UF2 mode regardless of running firmware.
3. **4-key combo**: hold **Q + Z + P + /** for ≥1 s.
4. **QK_BOOT keycode** (VIA-mapped, JeffOwOSun firmware only).
5. **Double-tap RESET button**.
6. **Open the case** — 4–6 M2 screws on bottom plate.

## Flashing

Right (master) half first. Copy the UF2 to the `RPI-RP2` mass-storage volume that appears.

```bash
cp lucky_studio_sofle_4x6_default.uf2 /e/RPI-RP2/   # adjust drive letter
```

## Keymap layers

| Layer | Index | Trigger | Purpose |
|---|---|---|---|
| `_BASE` | 0 | — | QWERTY with plain Shift/Ctrl |
| `_COLEMAK` | — | `TG(_COLEMAK)` | Colemak DH |
| `_FKEYS` | — | `LT(_FKEYS, KC_DEL)` | F-keys on right inner thumb |
| `_NAVNUM` | — | `LT(_NAVNUM, KC_SPC)` | Arrows + Nav on left, Colemak toggle on right |

Encoder (left half, all layers): CCW = `LCTL(KC_RGHT)`, CW = `LCTL(KC_LEFT)` (workspace switch). On `_NAVNUM`: CCW = `SPEED_DN`, CW = `SPEED_UP`.

## Agent status overlay

This keymap includes a **host_takeover** patch (~10 lines) that lets a host-side
Python helper drive the RGB matrix via stock VIA v3 commands. See the companion
repo [procyon-agent-status](https://github.com/Ivan-Malinovski/procyon-agent-status).

### What the patch adds

1. `static bool host_takeover = false;` — flag in `keymap.c`
2. `SPLIT_TRANSACTION_IDS_USER HOST_TAKEOVER_SYNC` in `config.h` — sync protocol
3. `user_host_takeover_sync_read/write()` — split RPC handlers
4. `rgb_matrix_indicators_advanced_user` returns `true` when `host_takeover` is set
5. `via_custom_value_command_kb` handles channel `0xFD` (GET/SET the flag)
6. `matrix_scan_user` syncs the flag to the slave half every 50 ms

### States (host-side Python)

| State | Effect | When |
|---|---|---|
| `working` | solid blue | agent processing |
| `idle` | slow cyan breath | agent waiting |
| `asking` | amber pulse | `ask_user_question` |
| `off` | restore prior RGB | agent done |

## Touchpad sensor tuning

| Parameter | Default | Current | Notes |
|---|---|---|---|
| `MXT_GAIN` | 10 | **8** | Tried 6/7 — too dead |
| `MXT_TOUCH_THRESHOLD` | 20 | **23** | 8/20 oversensitive; 6-7/20 too dead |

## Known pitfalls

1. **Do not compile against upstream qmk/qmk_firmware.** The maxtouch driver is not merged. Use JeffOwOSun's fork.
2. **`PROCYON_57_80` must be defined** in `config.h`.
3. **Right half is USB master.** Wrong cable = keyboard doesn't enumerate.
4. **Vendor firmware cannot be raw-HID written.** If locked out, use Bootmagic or the BOOTSEL+RESET trick.
5. **`SELECT_SOFT_SERIAL_SPEED 4`** in `config.h` reduces split serial speed to work around RP2040 PIO serial issues.
6. **Windows PTP recognition requires replug + Settings restart** after flashing.
