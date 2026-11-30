# ESP32-S3 IoT Carrier Board

Carrier board for the ESP32-S3 featuring JST 2.50mm peripheral ports, an onboard 3.3V/2A regulator, and per-pin signal conditioning.

![PCB sideview](img/pcb1.png)

## Features

- **5x 4-pin JST 2.50mm ports** for sensors and general I/O.
- **2x 6-pin JST 2.50mm ports** for I2C, SPI, or other multi-wire buses.
- **Onboard 3.3V regulator** rated up to **2A**.
- **Configurable signal pins** — each line is configured by populating specific footprints:
  1. **Direct to ESP32:** Solder a `0Ω` jumper on the series resistor pad for standard I/O.
  2. **Voltage Divider:** Populate the two divider resistor pads to step down higher-voltage signals.
  3. **Low-side MOSFET:** Populate the MOSFET and gate resistors to switch loads like LED strips, relays, or small motors.

## Pinout (4-pin JST 2.50mm)

All five 4-pin ports share the same pinout:

| Pin | Signal | Notes |
| :--- | :--- | :--- |
| **1** | `VCC (+)` | Power output for the connected device |
| **2** | `GND (-)` | Ground |
| **3** | `SIG_1` | Control pin 1 (Direct / Divider / MOSFET) |
| **4** | `SIG_2` | Control pin 2 (Direct / Divider / MOSFET) |

## Hardware Tips

- **Cutting the board down:** If you don't need all the ports and want a smaller footprint, you can trim off the bottom section of the PCB to remove the lower 2 or 4 ports. Silkscreen dots mark the cut lines so you can easily line up a straight cut.
- **Power terminal routing:** If the power terminal block orientation gets in the way of your enclosure or wiring, solder the screw terminal upside down (from the bottom side) to route the wires wherever you need.

## Schematics

<p align="center">
  <img src="img/schematic.png" alt="PCB schematic" height="400px">
  <img src="img/flex_io.png" alt="PCB flex_io-schematic" height="400px">
</p>

## Repository Contents

- **Schematics:** Full circuit diagrams.
- **Gerbers:** Fabrication files for PCB manufacturing.
- **BOM & Interactive HTML BOM (`ibom.html`):** Standard parts list plus an interactive browser-based placement guide for hand assembly.
- **3D Model:** `.step` file for enclosure design and fit checks.