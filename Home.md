# Welcome to the Crosses/Bridges Wiki

This wiki covers everything you need to build and customize your Crosses/Bridges split keyboard, powered by [ZMK firmware](https://zmk.dev/).

## Getting Started

### 1. Build Your Keyboard

Follow the [Soldering Guide](https://github.com/Good-Great-Grand-Wonderful/crosses/wiki/1.-Build-Guide-:-Soldering) for assembly instructions followed by the [Assembly Guide](https://github.com/Good-Great-Grand-Wonderful/crosses/wiki/2.-Build-Guide-:-Final-Assembly)

### 2. Flash the Firmware

Before customizing anything, you'll need to install the base firmware on both halves of your keyboard.

1. Plug the **right half** into your computer via USB.
2. Double-tap the reset button to enter bootloader mode—a drive called `NICENANO` should appear.
3. Drag and drop the `crosses_right-nice_nano_v2-zmk.uf2` file onto the drive (or copy it from your terminal).
4. The drive will disappear and the keyboard half will reboot automatically.
5. Repeat steps 1–4 for the **left half** using the corresponding `.uf2` file.
6. Flip the power switches on (push up) on each half to enable Bluetooth.

> **Tip:** Make sure you flash the correct `.uf2` file to each side—they are not interchangeable.

## Customizing Your Keymap

You have two options for customizing your layout:

### Option A: ZMK Studio (Easiest)

ZMK Studio lets you remap keys in real-time without reflashing firmware—perfect for quick tweaks and experimentation.

**How to use it:**

- **Web app:** Open [zmk.studio](https://zmk.studio/) in Chrome or Edge. Connect your keyboard via USB (Bluetooth is not supported in the browser).
- **Desktop app:** For Bluetooth support, download the native app for [Linux, macOS, or Windows](https://github.com/zmkfirmware/zmk-studio/releases).

The pre-built firmware files are already ZMK Studio compatible.

### Option B: Custom Firmware (Advanced)

For deeper customization (combos, macros, behaviors, etc.), you can build your own firmware using GitHub.

#### Base Templates

|Model | Template |
|---|---|
| 36 Key | [crosses-36-zmk-template](https://github.com/Good-Great-Grand-Wonderful/crosses-36-zmk-template)|
| 42 Key | [crosses-42-zmk-template](https://github.com/Good-Great-Grand-Wonderful/crosses-42-zmk-template)|
| 54 Key | [crosses-54-zmk-template](https://github.com/Good-Great-Grand-Wonderful/crosses-54-zmk-template)|


1. Click "Use this template" on the firmware repository to create your own copy.
2. Edit the `crosses.keymap` file in the `config` folder. See the [ZMK keymap documentation](https://zmk.dev/docs/features/keymaps) for syntax help, or use the [visual keymap editor](https://github.com/nickcoutsos/keymap-editor) for a more intuitive experience.
3. Commit and push your changes—GitHub Actions will automatically build new firmware.
4. Go to the **Actions** tab, click the latest workflow run, and download the `firmware` artifact (a `.zip` file).
5. Flash the new `.uf2` files to your keyboard using the steps above.

## Pinout
<img alt="CROSSES-PINOUT" src="https://github.com/user-attachments/assets/35936956-c291-44f8-9fbc-3880435a5ac8" />

