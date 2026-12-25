# PCB v2

v1 is the board made from `Radargun_Gerbers.zip` and `Gerbers/`. v2 is the current KiCad project and `Radargun_Gerbers_V2.zip`. The board outline, mounting holes and all existing connectors are unchanged.

## Changes

| Change | Parts | Why |
|---|---|---|
| USB-C port for flashing and charging | J5, R20, R21 | D-/D+ go to IO19/IO20, the native USB of the ESP32-S3. VBUS goes to the TP4056 module input. |
| USB protection | U5, R22, R23 | ESD protection, and the 22Ω series resistors Espressif recommends. |
| Boost converter capacitors | C14, C15 | 22µF at the MT3608 input and output. These were missing on v1. |
| Pull-down on HB100_EN | R24 | Keeps the radar off while the ESP32 boots or is being flashed. |
| Boost layout | R1, R2 moved | Makes room for C15 next to U3. The switch node trace is now 0.5mm wide. |

The schematic footprint of SW3 now says 12mm, which is what the PCB already had.

## Flashing over USB-C

1. Connect the battery and switch SW4 on. USB alone goes to the charger, not directly to the 3.3V rail.
2. Plug the USB-C cable into J5. The board shows up as a serial port (USB Serial/JTAG).
3. Upload. If the port does not appear: hold BOOT, tap RESET, release BOOT, then try again.

For serial logs over this port in the Arduino framework, set `ARDUINO_USB_MODE=1` and `ARDUINO_USB_CDC_ON_BOOT=1`. The UART header J1 still works as a backup.

## Check before ordering

- **TP4056 module**: wire all six pads by name (J3 pin 1 is the square pad: IN+, IN-, B+, B-, OUT+, OUT-). The pad order on the module is different from J3. Measure that IN- and OUT- are connected on your module.
- **One USB cable at a time**: the USB-C port on the TP4056 module is in parallel with J5.
- **Charge current**: these modules normally charge at 1A, which can be more than a PC USB port supplies. Lower it with the module's Rprog resistor if needed.
- **Case**: it needs an opening for J5 in the bottom edge. The centre is 53.3mm from the left board edge, seen from the front. The connector sticks out about 0.35mm. `Radargun.step`, `.svg` and `.png` in `KiCad/` still show v1.
- **Assembly**: J5 has 0.5mm pitch pins, so use hot air or a hot plate, or let JLCPCB place it.
