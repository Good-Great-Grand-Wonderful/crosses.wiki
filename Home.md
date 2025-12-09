<html><body>
<!--StartFragment--><html><head></head><body><h1>Welcome to the Crosses/Bridges Wiki</h1>
<p>This wiki covers everything you need to build and customize your Crosses/Bridges split keyboard, powered by <a href="https://zmk.dev/">ZMK firmware</a>.</p>
<hr>
<h2>Getting Started</h2>
<h3>1. Build Your Keyboard</h3>
<p>New to the build? Follow these guides in order:</p>
<ol>
<li><a href="https://github.com/Good-Great-Grand-Wonderful/crosses/wiki/1.-Build-Guide-:-Soldering">Soldering Guide</a> — solder the MCU, connectors, and hotswap sockets</li>
<li><a href="https://github.com/Good-Great-Grand-Wonderful/crosses/wiki/2.-Build-Guide-:-Final-Assembly">Final Assembly Guide</a> — install heat-set inserts, route cables, and close up the case</li>
</ol>
<h3>2. Flash the Firmware</h3>
<p>Before customizing anything, install the base firmware on both halves:</p>
<ol>
<li>Plug the <strong>right half</strong> into your computer via USB.</li>
<li>Double-tap the reset button to enter bootloader mode—a drive called <code>NICENANO</code> should appear.</li>
<li>Drag and drop <code>crosses_right-nice_nano_v2-zmk.uf2</code> onto the drive.</li>
<li>The drive will disappear and the keyboard half will reboot automatically.</li>
<li>Repeat steps 1–4 for the <strong>left half</strong> using the corresponding <code>.uf2</code> file.</li>
<li>Flip both power switches on (push up) to enable Bluetooth.</li>
</ol>
<blockquote>
<p><strong>Tip:</strong> Flash the correct <code>.uf2</code> file to each side—they are not interchangeable.</p>
</blockquote>
<hr>
<h2>Customizing Your Keymap</h2>
<h3>Option A: ZMK Studio (Easiest)</h3>
<p>ZMK Studio lets you remap keys in real-time without reflashing—perfect for quick tweaks and experimentation. The pre-built firmware is already ZMK Studio compatible.</p>

Platform | How to Connect
-- | --
Web app | USB only (Chrome or Edge)
Desktop app | USB or Bluetooth (Linux, macOS, Windows)


<h4>Build Process</h4>
<ol>
<li>Click <strong>Use this template</strong> on the appropriate repository to create your own copy.</li>
<li>Edit <code>config/crosses.keymap</code>. Refer to the <a href="https://zmk.dev/docs/features/keymaps">ZMK keymap documentation</a> or use the <a href="https://github.com/nickcoutsos/keymap-editor">visual keymap editor</a>.</li>
<li>Commit and push your changes—GitHub Actions builds the firmware automatically.</li>
<li>Go to the <strong>Actions</strong> tab, select the latest workflow run, and download the <code>firmware</code> artifact.</li>
<li>Flash the new <code>.uf2</code> files using the steps above.</li>
</ol>
<hr>
<h2>Reference</h2>
<h3>Pinout Diagram</h3>
&lt;img alt="Crosses/Bridges Pinout" src="https://github.com/user-attachments/assets/35936956-c291-44f8-9fbc-3880435a5ac8" /&gt;</body></html><!--EndFragment-->
</body>
</html># Welcome to the Crosses/Bridges Wiki

This wiki covers everything you need to build and customize your Crosses/Bridges split keyboard, powered by [[ZMK firmware](https://zmk.dev/)](https://zmk.dev/).

---

## Getting Started

### 1. Build Your Keyboard

New to the build? Follow these guides in order:

1. [[Soldering Guide](https://github.com/Good-Great-Grand-Wonderful/crosses/wiki/1.-Build-Guide-:-Soldering)](https://github.com/Good-Great-Grand-Wonderful/crosses/wiki/1.-Build-Guide-:-Soldering) — solder the MCU, connectors, and hotswap sockets
2. [[Final Assembly Guide](https://github.com/Good-Great-Grand-Wonderful/crosses/wiki/2.-Build-Guide-:-Final-Assembly)](https://github.com/Good-Great-Grand-Wonderful/crosses/wiki/2.-Build-Guide-:-Final-Assembly) — install heat-set inserts, route cables, and close up the case

### 2. Flash the Firmware

Before customizing anything, install the base firmware on both halves:

1. Plug the **right half** into your computer via USB.
2. Double-tap the reset button to enter bootloader mode—a drive called `NICENANO` should appear.
3. Drag and drop `crosses_right-nice_nano_v2-zmk.uf2` onto the drive.
4. The drive will disappear and the keyboard half will reboot automatically.
5. Repeat steps 1–4 for the **left half** using the corresponding `.uf2` file.
6. Flip both power switches on (push up) to enable Bluetooth.

> **Tip:** Flash the correct `.uf2` file to each side—they are not interchangeable.

---

## Customizing Your Keymap

### Option A: ZMK Studio (Easiest)

ZMK Studio lets you remap keys in real-time without reflashing—perfect for quick tweaks and experimentation. The pre-built firmware is already ZMK Studio compatible.

| Platform | How to Connect |
|----------|----------------|
| [[Web app](https://zmk.studio/)](https://zmk.studio/) | USB only (Chrome or Edge) |
| [[Desktop app](https://github.com/zmkfirmware/zmk-studio/releases)](https://github.com/zmkfirmware/zmk-studio/releases) | USB or Bluetooth (Linux, macOS, Windows) |

### Option B: Custom Firmware (Advanced)

For deeper customization—combos, macros, behaviors, and more—build your own firmware using GitHub.

#### Firmware Templates

| Model | Template Repository |
|-------|---------------------|
| 36 Key | [[crosses-36-zmk-template](https://github.com/Good-Great-Grand-Wonderful/crosses-36-zmk-template)](https://github.com/Good-Great-Grand-Wonderful/crosses-36-zmk-template) |
| 42 Key | [[crosses-42-zmk-template](https://github.com/Good-Great-Grand-Wonderful/crosses-42-zmk-template)](https://github.com/Good-Great-Grand-Wonderful/crosses-42-zmk-template) |
| 54 Key | [[crosses-54-zmk-template](https://github.com/Good-Great-Grand-Wonderful/crosses-54-zmk-template)](https://github.com/Good-Great-Grand-Wonderful/crosses-54-zmk-template) |

#### Build Process

1. Click **Use this template** on the appropriate repository to create your own copy.
2. Edit `config/crosses.keymap`. Refer to the [[ZMK keymap documentation](https://zmk.dev/docs/features/keymaps)](https://zmk.dev/docs/features/keymaps) or use the [[visual keymap editor](https://github.com/nickcoutsos/keymap-editor)](https://github.com/nickcoutsos/keymap-editor).
3. Commit and push your changes—GitHub Actions builds the firmware automatically.
4. Go to the **Actions** tab, select the latest workflow run, and download the `firmware` artifact.
5. Flash the new `.uf2` files using the steps above.

---

## Reference

### Pinout Diagram

<img alt="Crosses/Bridges Pinout" src="https://github.com/user-attachments/assets/35936956-c291-44f8-9fbc-3880435a5ac8" />