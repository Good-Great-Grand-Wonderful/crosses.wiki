# Build Guide : Final Assembly

## Before You Begin

- Complete the [Soldering Guide](https://github.com/Good-Great-Grand-Wonderful/crosses/wiki/Build-Guide-%E2%80%90-Soldering) for both halves before proceeding.
- Work on a clean, well-lit surface—small parts can escape easily.
- Take your time with cable routing. Pinched wires are the most common source of build issues.

---

## Heat-Set Inserts

![burn-in-case-inserts](https://github.com/user-attachments/assets/a29bda48-5899-41f2-953b-8dbf3147ac2e)

Using a soldering iron with a heat-set insert tip (or a standard tip at ~220°C), press each insert into place until it sits flush with the plastic. Allow the plastic to cool before moving the part.

**Insert locations:**
- 4× per matrix case
- 4× per thumb case
- 2× per trackball carrier top

> **Tip:** Let gravity do the work—apply gentle, steady pressure and let the heat sink the insert. Forcing it can melt the surrounding plastic or seat the insert at an angle.

---

## Thumb Assembly : Connectors

This section connects the trackball sensor and matrix PCB to your thumb unit. Read through all the steps before starting—the order matters.

---

### FFC Cable

![insert-fcc](https://github.com/user-attachments/assets/de3f39a5-ec18-420e-9e83-8941981e76b2)

Locate the FFC (flat flexible cable) connector on the thumb PCB. Gently lift the clamshell latch with a fingernail or plastic spudger—it flips up, not out.

Insert the FFC cable with the **blue strip facing up**. Push it in until it stops, then press the latch closed to lock it in place.

---

### Trackball Sensor Cable

![insert-6P-JST](https://github.com/user-attachments/assets/61cb0252-2fbd-4049-8dff-6a58de380a02)

Connect the six-pin JST cable from the trackball sensor to its matching connector on the thumb PCB. The connector is keyed—it only fits one way.

---

### Battery Cable

> ⚠️ **Caution:** Li-Po batteries can be dangerous if mishandled. Never crush, puncture, or short the battery wires. If you see any damage to the battery or its wiring, do not proceed.

![insert-battery-JST](https://github.com/user-attachments/assets/0a0f76a1-3f3b-4264-a53b-2195703b58c9)

This is the trickiest part of the build. Before connecting the battery:

1. Guide the battery's JST cable through the square window in the matrix case.
2. Then connect it to the JST socket on the bottom of the thumb PCB.

Routing the cable *before* connecting ensures enough slack to work with during final assembly.

---

## Thumb Assembly : Mounting

![install-thumb-fastener](https://github.com/user-attachments/assets/b2390e7e-0368-4395-9c9b-fc6d455d312d)

Carefully lower the thumb PCB into the thumb case, keeping all cables clear of the screw bosses and edges. Take your time—repositioning is much easier now than after fasteners are installed.

Once you're confident no wires are pinched, install a single **M3×5mm fastener** to loosely secure the PCB. Don't fully tighten yet; you may need to adjust during final assembly.

---

## Trackball Carrier

### Carrier Mount

![install-trackball-mount](https://github.com/user-attachments/assets/73c0a49c-2dcd-4291-9cfd-4f4aa45fb7aa)

Attach the carrier mount to the thumb assembly. Orient it so the **longer foot faces the key sockets**.

---

### Static Bearings

![install-static-bearings](https://github.com/user-attachments/assets/ce32dc3e-b9bd-46f7-b3ce-fc3f8289d32c)

Place the three 5mm static bearings into their cradles on the carrier base. They should sit loosely—the trackball will hold them in place once assembled.

---

### Carrier Top

![install-carrier-base](https://github.com/user-attachments/assets/384072b4-5d99-4093-ba62-79f45dcc317f)

Align the carrier top with the base, ensuring the **arrows on both pieces point toward the matrix**. Secure with two **M3×12mm fasteners**.

---

## Matrix Assembly

### Attaching the Matrix

![attach-matrix](https://github.com/user-attachments/assets/fd2545cd-fd13-4713-b737-31185c131f51)

Position the matrix case over the thumb assembly. Before seating it:

- Route the trackball sensor cable through the window in the matrix case.
- Route the FFC cable through the same window.

Lower the matrix case onto the thumb assembly, double-checking that no wires are caught between the two housings, and fasten using the correct mounting holes for your variant using two M3x8 fasteners

B holes are for Bridges
C holes are for Crosses

---

### Cable Management

![fold-z-on-fcc](https://github.com/user-attachments/assets/987e6cba-5ef8-4b5f-996f-89591ca2d638)

Clearance inside the case is tight. To ensure a clean fit:

1. Fold the FFC cable into a gentle "Z" shape—this absorbs the excess length without sharp bends.
2. Arrange the trackball sensor wires so they do not get pinched.

![under-the-hood](https://github.com/user-attachments/assets/b605ede8-b512-40e6-92ff-d019d3408f01)

Here's a reference photo showing proper cable routing. The PCB should drop into the matrix case without force. If you feel resistance, stop and check for pinched wires.

> ⚠️ **Important:** Verify that no wires are crushed, kinked, or shorting against exposed pads. A pinched Li-Po wire is a fire hazard.

---

### Final Fasteners

![install-remaining-fasteners](https://github.com/user-attachments/assets/d6450141-278c-4fc1-b525-9a22dddf7cb3)

Once everything is seated cleanly, install the remaining **M3×5mm fasteners** to secure the assembly. Tighten in a cross pattern to ensure even pressure.

---

## Finished

![all-assembled](https://github.com/user-attachments/assets/8f4c6a44-9549-411c-ad62-e71f9d443ba9)

Your keyboard half is now fully assembled and ready for switches and a trackball. Repeat the entire process for the other side.

---

## Next Steps

- Install your switches and keycaps.
- Drop the trackball into its carrier.
- Start customizing your keymap!