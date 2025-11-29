# Build Guide

## Before You Begin

- Use the recommended temperature for your solder.
- Components go on the side where their outline is printed on the silkscreen.

---

## Thumb Assembly

![1-Needed-Components](https://github.com/user-attachments/assets/29a0dd69-2eff-46b6-bf6b-56b0faab88ad)

**Components needed:**
- 1× Thumb PCB
- 1× Reset switch
- 1× Power switch
- 1× JST battery connector
- 1× MCU
- 2× MCU pin headers

---

### Battery Connector

![2-Bottom-Components](https://github.com/user-attachments/assets/dbc1866f-98b4-4212-b7f9-c201454191c6)

Start with the JST connector and power switch as they become inaccessible once the MCU is in place.

![3-Place-JST-Connector](https://github.com/user-attachments/assets/3f74da91-4f8e-4836-b5a1-fe05bf91f87e)

Place the JST connector, paying close attention to its orientation.

![4-Solder-JST](https://github.com/user-attachments/assets/da28f552-fec3-4316-ad15-58499c2d4069)

Flip the board and solder the connector. Tack one pin first, check alignment, then solder the remaining pin.

---

### Power Switch

![5-Place-Switch](https://github.com/user-attachments/assets/b8067961-4a7b-466e-850b-f7f7af2e1716)

Flip the board back over and place the power switch. Note that the silkscreen outline wraps around the component to indicate correct positioning.

![6-Solder-Switch](https://github.com/user-attachments/assets/7bb3d512-d840-46ea-a887-5295405352e7)

Solder one pin, adjust alignment as needed, then finish the remaining pins.

![6-1-Clip-Switch-Pins](https://github.com/user-attachments/assets/fd6c2bbd-b111-47c7-a948-033de893da7c)

After soldering, clip the pins short to provide clearance for the MCU.

---

### Reset Button

![7-Place-Reset](https://github.com/user-attachments/assets/53d5968e-70c8-4e17-912e-2325eca9e213)

Place the reset switch on the top side of the PCB, flip, and solder using the same one-pin-first technique.

![7-1-Clip-Reset-Legs](https://github.com/user-attachments/assets/d7f898c3-bf8f-4184-88bf-b28a33b9757d)

Clip the pins flush, just as you did with the power switch.

---

### MCU

![8-Clip-Pin-Header](https://github.com/user-attachments/assets/160c4763-9fdc-4b26-906f-5444af359ee3)

Remove one pin from each header strip so the length matches the MCU footprint.

![9-Solder-Pin-Headers](https://github.com/user-attachments/assets/a8123d18-f3a2-4656-9b6f-a6cd18b180b1)

Tack each header in place with a single joint, then verify alignment before soldering the rest.

![10-Test-Fit-MCU](https://github.com/user-attachments/assets/be1e5beb-b6b1-489a-860c-4aaf77520a46)

Test-fit the MCU on the headers to confirm alignment. Spot-check as you solder to avoid locking in any misalignment.

![11-Solder-MCU](https://github.com/user-attachments/assets/1e272800-3ffe-4201-85cf-4d3b1bb41ee9)

Solder the MCU to the headers. Work quickly—the MCU is heat-sensitive. Also, it's a good idea to test your MCUs *before* soldering them in.

---

### Optional: Bench Testing

If you've already verified your MCUs work, flash the firmware now—before the time-consuming hotswap soldering.

To test, open a web-based keyboard tester and use tweezers to short random hotswap pads. If you hear keystrokes register, the keyboard is good. Follow that with some finger waves over each trackpad sensor lens to confirm the expected behavior (scroll on the left, mouse movement on the right). Only proceed with hotswaps once everything checks out.

---

## Hotswaps

![12-Tin-Hotswap-Pads](https://github.com/user-attachments/assets/c0a1ad56-9497-4c22-a802-dab3740af885)

Pre-tin the pads, then place each hotswap socket in the correct orientation.

![13-Solder-Hotswaps](https://github.com/user-attachments/assets/50b7d21d-ac5f-4d6f-8f7c-892def65671b)

Touch your tinned iron tip to each pad to reflow the solder and secure the socket. Check that every joint looks clean and that the sockets sit flat against the PCB.

![14-Fully-Assembled-Thumb](https://github.com/user-attachments/assets/852daef2-c561-4779-8edc-26fad7b74184)

The most complex part of the build is done—congratulations!

---

## Next Steps

If you skipped bench testing, repeat the entire thumb assembly sequence for the other side. Then move on to the matrix PCBs, which are straightforward by comparison.