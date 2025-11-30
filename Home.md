# Welcome to the Crosses/Bridges wiki!

## Soldering/Assembly

[Soldering Guide](https://github.com/Good-Great-Grand-Wonderful/crosses/wiki/Build-Guide-%E2%80%90-Soldering)

## Keymap Customization with ZMK Studio

ZMK Studio provides runtime update functionality to ZMK powered devices, allowing users to change their keymap layers without flashing new firmware to their keyboards.

The firmware files provided above are compatible with ZMK Studio. You can use the firmware files to flash your Corne Wireless and then use ZMK Studio to customize your keymap.

You can use ZMK Studio with Chrome/Edge at https://zmk.studio/. The web app does not support updating via BLE, but the native app does.

To use the native app for Linux, macOS, or Windows, download the appropriate file from the [latest release](https://github.com/zmkfirmware/zmk-studio/releases).

## Custom Firmware

After using the template in the top right corner, your firmware will now be built by GitHub Actions.

Now you can edit the crosses.keymap file to your liking. You can find this file in the config folder. For documentation on customizing your keymap, check out the [ZMK documentation](https://zmk.dev/docs/features/keymaps). Alternatively, use the [visual online keymap editor by Nick Coutsos](https://github.com/nickcoutsos/keymap-editor), which makes things really easy!

After adjusting the keymap and saving your changes in GitHub, a new firmware file will be built. You can find the firmware files in the Actions tab. Click the latest workflow and then click the firmware artifact under the Artifacts section at the bottom. A zip file with the firmware will be downloaded.

Now you can update your keyboard with the new firmware.

