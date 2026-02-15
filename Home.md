# Welcome to the Crosses/Bridges Wiki

This wiki covers everything you need to build and customize your Crosses/Bridges split keyboard, powered by [ZMK firmware](https://zmk.dev/).

Need help? [Join the Discord!](https://discord.gg/uQb9UgrGbe)

---

## Getting Started

### 1. Build Your Keyboard

New to the build? Follow these guides in order:

1. [Soldering Guide](https://github.com/Good-Great-Grand-Wonderful/crosses/wiki/1.-Build-Guide-%E2%80%90-Soldering) — solder the MCU, connectors, and hotswap sockets
2. [Final Assembly Guide](https://github.com/Good-Great-Grand-Wonderful/crosses/wiki/2.-Build-Guide-%E2%80%90-Final-Assembly) — install heat-set inserts, route cables, and close up the case

### 2. Flash the Firmware

Before customizing anything, install the base firmware on both halves:

1. Plug the **right half** into your computer via USB.
2. Double-tap the reset button to enter bootloader mode—a drive called `NICENANO` should appear.
3. Drag and drop `crosses<size>_right.uf2` onto the drive.
4. The drive will disappear and the keyboard half will reboot automatically.
5. Repeat steps 1–4 for the **left half** using the corresponding `.uf2` file.
6. Flip both power switches on (push up) to enable Bluetooth.

> [!TIP]
> Flash the correct `.uf2` file to each side—they are not interchangeable.

---

## Customizing Your Keymap

### Option A: ZMK Studio (Easiest)

ZMK Studio lets you remap keys in real-time without reflashing—perfect for quick tweaks and experimentation. The [pre-built firmware](https://github.com/Good-Great-Grand-Wonderful/crosses/releases) is already ZMK Studio compatible.

| Platform | How to Connect |
| --- | --- |
| [Web app](https://zmk.studio/) | USB only (Chrome or Edge) |
| [Desktop app](https://github.com/zmkfirmware/zmk-studio/releases) | USB or Bluetooth (Linux, macOS, Windows) |

### Option B: Custom Firmware (Advanced)

For deeper customization—combos, macros, behaviors, and more—build your own firmware using GitHub.

#### Firmware Templates

| Model | Template Repository |
| --- | --- |
| 36 Key | [crosses-36-zmk-template](https://github.com/Good-Great-Grand-Wonderful/crosses-36-zmk-template) |
| 42 Key | [crosses-42-zmk-template](https://github.com/Good-Great-Grand-Wonderful/crosses-42-zmk-template) |
| 54 Key | [crosses-54-zmk-template](https://github.com/Good-Great-Grand-Wonderful/crosses-54-zmk-template) |

#### Build Process

1. Click **Use this template** on the appropriate repository to create your own copy.
2. Edit `config/crosses.keymap`. Refer to the [ZMK keymap documentation](https://zmk.dev/docs/features/keymaps) or use the [visual keymap editor](https://github.com/nickcoutsos/keymap-editor).
3. Commit and push your changes—GitHub Actions builds the firmware automatically.
4. Go to the **Actions** tab, select the latest workflow run, and download the `firmware` artifact.
5. Flash the new `.uf2` files using the steps above.

---

## Reference

### Pinout Diagram

![Crosses/Bridges Pinout](https://github.com/user-attachments/assets/35936956-c291-44f8-9fbc-3880435a5ac8)