
Rules to follow:
- Follow the recommended temperature for your selected solder
- If there is a component outline on the silkscreen then that's the side the component is placed on.

Let's get cracking
## Thumb Assembly 

![1-Needed-Components](https://github.com/user-attachments/assets/29a0dd69-2eff-46b6-bf6b-56b0faab88ad)

Components needed: 
- 1x Thumb PCB
- 1x Reset switch
- 1x JST Battery connector
- 1x MCU
- 2x MCU Pin headers

### Battery Connector

![2-Bottom-Components](https://github.com/user-attachments/assets/dbc1866f-98b4-4212-b7f9-c201454191c6)

We'll be soldering the JST and power switch first as these are impossible to get to if you solder the MCU into place.

![3-Place-JST-Connector](https://github.com/user-attachments/assets/3f74da91-4f8e-4836-b5a1-fe05bf91f87e)

Place the JST connector with careful consideration to the orientation

![4-Solder-JST](https://github.com/user-attachments/assets/da28f552-fec3-4316-ad15-58499c2d4069)

Flip the board and solder into place. (I like to solder one pin and adjust the alignment if needed before continuing with the remaining pin)

### Power switch

![5-Place-Switch](https://github.com/user-attachments/assets/b8067961-4a7b-466e-850b-f7f7af2e1716)

Flip the board back, and place the power switch into position, note that the silkscreen outline wraps around the component.

![6-Solder-Switch](https://github.com/user-attachments/assets/7bb3d512-d840-46ea-a887-5295405352e7)

Solder one pin and make any adjustments needed for proper alignment.

![6-1-Clip-Switch-Pins](https://github.com/user-attachments/assets/fd6c2bbd-b111-47c7-a948-033de893da7c)

Clip the pins a bit for MCU clearance after soldering

### Reset button

![7-Place-Reset](https://github.com/user-attachments/assets/53d5968e-70c8-4e17-912e-2325eca9e213)

Now it's time for the reset switch. Place the component on the top side of the PCB and flip to solder in place, using the same "one pin then check alignment" trick stated in previous steps.!

![7-1-Clip-Reset-Legs](https://github.com/user-attachments/assets/d7f898c3-bf8f-4184-88bf-b28a33b9757d)

Carefully clip the pins for the reset switch much in the same way you did with the power switch pins.

### MCU

![8-Clip-Pin-Header](https://github.com/user-attachments/assets/160c4763-9fdc-4b26-906f-5444af359ee3)

Cut one pin off of each side from the provided MCU pin headers

![9-Solder-Pin-Headers](https://github.com/user-attachments/assets/a8123d18-f3a2-4656-9b6f-a6cd18b180b1)

Tack the headers in using one solder joint and again check for alignment

![10-Test-Fit-MCU](https://github.com/user-attachments/assets/be1e5beb-b6b1-489a-860c-4aaf77520a46)

Test fit the MCU to verify that you have proper alignment on the headers before proceeding to solder all the pin header joints. Spot check as you go to ensure you're not creating a problem when you are ready to solder the MCU.

![11-Solder-MCU](https://github.com/user-attachments/assets/1e272800-3ffe-4201-85cf-4d3b1bb41ee9)

Solder the MCU to the pin headers. This heat sensitive part so try not to cook the MCU. It's also a great idea to test your MCU's _before_ soldering them into the board. 

#### Optional Bench Testing

Since I know my MCUs work, I solder up the remaining side, and flash the appropriate firmware onto each. (This happens _before_ the long task of soldering the hotswaps.)

I load up a web based keyboard tester, then use tweezers to short the pads for random hotswaps. If I hear clicks then I know I'm good. Then I wiggle my finger over the sensor lens on each side and vet that the expected action happens (scroll from left sensor, and mousing from right) it is only then that I proceed with soldering the hotswaps.

## Hotswaps

![12-Tin-Hotswap-Pads](https://github.com/user-attachments/assets/c0a1ad56-9497-4c22-a802-dab3740af885)

Tin the pads with solder and place the hotswaps in the correct orientation

![13-Solder-Hotswaps](https://github.com/user-attachments/assets/50b7d21d-ac5f-4d6f-8f7c-892def65671b)

From there proceed to tin your soldering iron a bit and use the tip to set the solder joint on each pad of each hot swap. Ensure the joints look good and that the hotswaps are sitting nice and flat.

![14-Fully-Assembled-Thumb](https://github.com/user-attachments/assets/852daef2-c561-4779-8edc-26fad7b74184)

The most complex portion of the job is over! congratulations!

If you didn't bench test then you need to repeat the entire sequence for the other side, followed by the matrix PCBs, which are super straight forward