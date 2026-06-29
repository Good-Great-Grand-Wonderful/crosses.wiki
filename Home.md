# Welcome to the Crosses/Bridges Wiki

> [!IMPORTANT]
> Looking for V2 documentation? go here: https://github.com/Good-Great-Grand-Wonderful/crosses-v2/wiki

This wiki covers everything you need to build and customize your Crosses/Bridges split keyboard, powered by [ZMK firmware](https://zmk.dev/).

Need help? [Join the Discord!](https://discord.gg/uQb9UgrGbe)

---

## Getting Started

### 1. Build Your Keyboard

New to the build? Follow these guides in order:

1. [Soldering Guide](https://github.com/Good-Great-Grand-Wonderful/crosses/wiki/1.-Build-Guide-%E2%80%90-Soldering) — solder the MCU, connectors, and hotswap sockets
2. [Final Assembly Guide](https://github.com/Good-Great-Grand-Wonderful/crosses/wiki/2.-Build-Guide-%E2%80%90-Final-Assembly) — install heat-set inserts, route cables, and close up the case

### 2. Flash the Firmware

For the default experience with ZMK Studio support, you will need to flash the firmware to both halves of the keyboard. To proceedm, you will need a:
- USB-C cable
- Computer
- The `.uf2` files for your Crosses/Bridges variant

Find the latest release for pre-built firmware [on the releases page](https://github.com/Good-Great-Grand-Wonderful/crosses/releases).

1. Plug in the right side of the keyboard into your computer via USB.
2. Double-tap the reset button to enter bootloader mode. A storage drive named `NICENANO` should appear.
3. Drag and drop `crosses<size>_right.uf2` onto the root of the `NICENANO` drive.
4. Once the copying has completed, the `NICENANO`drive will disconnect. The keyboard half will reboot automatically.
5. Repeat steps 1–4 for the left side of the keyboard. using the corresponding `.uf2` file.

> [!CAUTION]
> Flash the correct `.uf2` file to each side—they are **not** interchangeable.

### 3. Connect Your Keyboard

Now that your keyboard is assembled and flashed, it's time to connect it to your computer. The right side of the keyboard is the primary (listener) side and is how the left side of the keyboard communicates with your computer - a direct connection to only the left side is not supported.

#### Wired Connection

1. Connect the right side of the keyboard to your computer using a USB cable.
2. Flip the power switch on the left side of the keyboard to power on the keyboard. The left side should automatically be detected by the right side.
3. Start typing!

#### Bluetooth Connection

1. Flip both power switches on both sides of the keyboard to power on the keyboard. Bluetooth should automatically be enabled.
2. On your computer, open your Bluetooth management and add a new device.
3. Connect to the `Crosses` device that appears.
4. Start typing!

> [!TIP]
> You're able to connect to multiple Bluetooth devices. The default firmware has Bluetooth device selection in the lower layer.
---

## Customizing Your Keymap

### Option A: ZMK Studio (Easiest)

ZMK Studio lets you remap keys in real-time without reflashing—perfect for quick tweaks and experimentation. The pre-built firmware is already ZMK Studio compatible.

| Platform | How to Connect |
| --- | --- |
| [Web app](https://zmk.studio/) | USB only (Chrome or Edge) |
| [Desktop app](https://github.com/zmkfirmware/zmk-studio/releases) | USB or Bluetooth (Linux, macOS, Windows) |

### Option B: Custom Firmware (Advanced)

For deeper customization — combos, macros, behaviors, and more - set up your computer to use the ZMK CLI and GitHub Actions to build your own custom firmware! Follow the [ZMK User Setup Guide](https://zmk.dev/docs/user-setup) to set up your computer and use the appropriate [firmware template](#firmware-templates) for your Crosses/Bridges variant in the ZMK CLI instructions to get started.

#### Build Process

1. Click **Use this template** on the appropriate repository to create your own copy.
2. Edit `config/crosses.keymap`. Refer to the [ZMK keymap documentation](https://zmk.dev/docs/features/keymaps) or use the [visual keymap editor](https://github.com/nickcoutsos/keymap-editor).
3. Commit and push your changes—GitHub Actions builds the firmware automatically.
4. Go to the **Actions** tab, select the latest workflow run, and download the `firmware` artifact.
5. Flash the new `.uf2` files using the steps above.

---

## Reference

### Firmware Templates

| Model | Template Repository |
| --- | --- |
| 36 Key | [crosses-36-zmk-template](https://github.com/Good-Great-Grand-Wonderful/crosses-36-zmk-template) |
| 42 Key | [crosses-42-zmk-template](https://github.com/Good-Great-Grand-Wonderful/crosses-42-zmk-template) |
| 54 Key | [crosses-54-zmk-template](https://github.com/Good-Great-Grand-Wonderful/crosses-54-zmk-template) |

### Pinout Diagram

![Crosses/Bridges Pinout](https://github.com/user-attachments/assets/35936956-c291-44f8-9fbc-3880435a5ac8)