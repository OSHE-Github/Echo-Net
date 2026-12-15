# Reader Assembly & Firmware

This guide walks through soldering the EchoNet reader PCB, preparing and assembling the 3D-printed enclosure with M2 heat inserts, and flashing the firmware.

## 1. Solder the board

Follow this soldering order so tight connectors and tall components do not get in the way of later joints:

1. Solder the **USB-C** connector and the **microSD card tray** first while the board sits flat with plenty of clearance.
2. Solder all remaining **SMD components** (resistors, capacitors, diodes, MOSFETs, and surface-mount modules/ICs).
   - Check orientation on polarized parts, diodes, and ICs, and inspect for solder bridges or cold joints.
3. Solder all **through-hole components** (switches, test points, and any through-hole ICs/parts).
4. Solder the **header pins** last so tall pins do not block access to nearby components or tilt the board during earlier steps.
   - Verify continuity across power and ground rails with a multimeter before powering anything on.

## 2. Print the case, install heat inserts, and mount the board

1. 3D print the reader enclosure parts.
2. Press **M2 heat inserts** into the designated bosses on the printed case using a soldering iron set to the appropriate temperature for your filament.
   - Keep the tip aligned straight with each insert so it seats flush without mushrooming the surrounding plastic.
3. Seat the soldered board into the case and secure it with fasteners into the M2 heat inserts.
4. Apply a small amount of glue to the **case stake** (retention post) to stop the board from pushing back against the case when inserting cables or handling the unit.

<p align="center">
<img src="../Media/Board_Hot_Glued.jpg" width="275">
</p>

6. Add a small dab of **hot glue** to the **U.FL** connector once seated, as U.FL connections tend to work loose or pop off easily.

<p align="center">
<img src="../Media/UFL_Hot_Glued.jpg" width="275">
</p>

## 3. Flash the firmware

1. Seat any socketed modules/boards onto their headers and connect the unit to your computer over USB.
2. Compile and upload the firmware using the instructions in the [Software Setup Guide](Software_Setup_Guide.md).
   - Verify that the upload completes without serial errors and check the serial monitor for expected startup output.

---
# RFID Tags
1. Cut tag down to desired size from full sheet
   
<p align="center">
<img src="../Media/Sheet_of_RFID_Antennas.webp" width="275">
</p>

2. Use solder paste and a heat gun to carefully solder on RFID Tag
   
<p align="center">
<img src="../Media/Soldered_Tag.jpg" width="275">
</p> 

---

# Antenna

1. Download the `.stl` file for the antenna case.
2. 3D print the case.
   - Requires two identical halves.

<div align="center">
<img src="../Media/antennaPrint.png" alt="Final Assembled Reader" width="229" height="256" style="transform: rotate(45deg);">
</div>

3. Cut 2 pieces of **8 Gauge** copper wire to **73 cm** each.
4. Use a hammer to flatten one end of each wire.
5. Drill a small hole through the flattened copper end.
   - This hole provides thermal relief when soldering.

<div align="center">
<img src="../Media/Wiresolder.jpg" alt="Final Assembled Reader" width="229" height="256" style="transform: rotate(45deg);">
</div>

6. Solder a short wire between the SMA port and the hole in the copper wire.
   - Leave enough slack so the copper wire can sit cleanly in the case grooves and reach the SMA port at the bottom.

<div align="center">
<img src="../Media/SMAwireSaulder.jpg" alt="Final Assembled Reader" width="229" height="256" style="transform: rotate(45deg);">
</div>

7. Confirm that both copper wires and the SMA port sit properly in their channels before screwing the two case halves together.
8. Connect the antenna to the SMA port on the reader.

<div align="center">
<img src="../Media/finishAntenna.jpg" alt="Final Assembled Reader" width="229" height="256" style="transform: rotate(45deg);">
</div>
