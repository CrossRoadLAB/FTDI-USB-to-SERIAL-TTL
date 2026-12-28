# CrossRoad LAB USB to Serial TTL

![Revision](https://img.shields.io/badge/revision-1.0-blue.svg) ![CH340G](https://img.shields.io/badge/CH340G-lightgrey.svg) ![License](https://img.shields.io/badge/license-GPL--3.0-green.svg)

**An open-source USB to serial (TTL) converter for programming microcontroller boards.**

It connects a computer to the serial port of a microcontroller, with a DTR output for automatic reset. It was designed to program the CrossRoad LAB 1284P boards and works with any 5 V board that has a UART.

![3D render of the USB to serial converter](docs/images/render.jpg)

> [!NOTE]
> The repository name uses "FTDI" as the common name for this type of adapter. The chip on this board is a **WCH CH340G**, so it needs the CH340 driver, not the FTDI one.

## Contents

- [Features](#features)
- [Pinout](#pinout)
- [Driver](#driver)
- [Usage](#usage)
- [Hardware](#hardware)
- [Gallery](#gallery)
- [Order the PCB](#order-the-pcb)
- [Related projects](#related-projects)
- [License](#license)

## Features

- **CH340G** USB to serial converter with a 12 MHz crystal.
- **Micro-USB** connector.
- **6-pin, 2.54 mm header** with 5V, 3.3V, TX, RX, DTR and GND.
- **DTR output** to reset the board automatically before an upload.
- Power, TX and RX LEDs.
- Four 2 mm mounting holes.

## Pinout

Header **H1**, starting from the square pad:

| Pin | Label | Direction | Function |
| :---: | :--- | :--- | :--- |
| 1 | 5V | Output | 5 V from USB |
| 2 | 3.3V | Output | CH340G internal regulator, reference only |
| 3 | TX | Output | Data to the microcontroller, through 1 kΩ |
| 4 | RX | Input | Data from the microcontroller |
| 5 | DTR | Output | Automatic reset |
| 6 | GND | – | Ground |

> [!WARNING]
> The 3.3 V pin is connected to the CH340G's internal regulator (pin V3), which can only supply a very small current. Do not use it to power a board. The signals are at about 5 V: use a level shifter with microcontrollers that only accept 3.3 V.

## Driver

| System | Driver |
| :--- | :--- |
| Windows | [CH341SER](https://www.wch-ic.com/downloads/CH341SER_ZIP.html) from WCH |
| macOS | [CH34XSER_MAC](https://www.wch-ic.com/downloads/CH34XSER_MAC_ZIP.html) from WCH |
| Linux | Included in the kernel (`ch341` module) |

## Usage

| Converter | Target board | Notes |
| :--- | :--- | :--- |
| 5V | 5V | Only if the board has no other power supply |
| GND | GND | Always required |
| TX | RX | |
| RX | TX | |
| DTR | DTR | For automatic reset |

> [!CAUTION]
> Use individual jumper wires and follow the labels. The CrossRoad LAB **MEGA 1284P** and **MICRO 1284P** have a different pin order on their serial header. A straight 6-pin cable would swap 5V with 3.3V and DTR with GND.

Connect the USB cable, select the new port in the Arduino IDE and upload.

## Hardware

The board has two layers and measures 45.7 × 22.9 mm.

| Top | Bottom |
| :---: | :---: |
| ![Top view](docs/images/render-top.jpg) | ![Bottom view](docs/images/render-bottom.jpg) |

### Schematic

![Schematic](docs/Schematic_CrossRoad_LAB_USB_to_Serial_TTL_Rev1.png)

### Files

| File | Contents |
| :--- | :--- |
| [`PCB/Gerber_CrossRoad_LAB_USB_to_Serial_TTL_Rev1.zip`](PCB/Gerber_CrossRoad_LAB_USB_to_Serial_TTL_Rev1.zip) | Gerber and drill files, ready for production |
| [`PCB/BOM_CrossRoad_LAB_USB_to_Serial_TTL_Rev1.csv`](PCB/BOM_CrossRoad_LAB_USB_to_Serial_TTL_Rev1.csv) | Bill of materials with LCSC part numbers |
| [`docs/3d/CrossRoad_LAB_USB_to_Serial_TTL_Rev1.glb`](docs/3d/CrossRoad_LAB_USB_to_Serial_TTL_Rev1.glb) | Detailed 3D model with textures |
| [`docs/3d/CrossRoad_LAB_USB_to_Serial_TTL_Rev1.step`](docs/3d/CrossRoad_LAB_USB_to_Serial_TTL_Rev1.step) | CAD model for enclosure design |

The 3D models were generated from the Gerber files. In the STEP file the board outline and holes are exact, while components are simplified volumes. Check the dimensions of your parts before manufacturing an enclosure.

### Bill of materials

| Ref. | Component | Package | Qty | LCSC |
| :--- | :--- | :--- | :---: | :--- |
| C1, C2 | 22 pF capacitor | Radial, 2.54 mm | 2 | [C9316](https://www.lcsc.com/search?q=C9316) |
| C4 | 10 µF capacitor | Radial, 2.54 mm | 1 | – |
| C3, C5, C6 | 100 nF capacitor | Radial, 2.54 mm | 3 | [C72322](https://www.lcsc.com/search?q=C72322) |
| D1 | 1N4007 | DO-41 | 1 | [C106903](https://www.lcsc.com/search?q=C106903) |
| H1 | Male pin header 1×6 | 2.54 mm | 1 | [C37208](https://www.lcsc.com/search?q=C37208) |
| R1, R2, R3 | 220 Ω resistor | Axial, 7.62 mm | 3 | – |
| R4 | 1 kΩ resistor | Axial, 7.62 mm | 1 | – |
| ON, RX, TX | 5 mm red LED | 5 mm THT | 3 | – |
| U1 | CH340G | SOP-16 | 1 | [C14267](https://www.lcsc.com/search?q=C14267) |
| USB | Micro-USB connector | SMD | 1 | [C10418](https://www.lcsc.com/search?q=C10418) |
| X1 | 12 MHz crystal | HC-49US | 1 | [C258979](https://www.lcsc.com/search?q=C258979) |

## Gallery

| Detail | Back |
| :---: | :---: |
| ![Detail view](docs/images/render-detail.jpg) | ![Rear view](docs/images/render-back.jpg) |

**The assembled board**

<img src="https://user-images.githubusercontent.com/83240004/131410845-d369e56d-91d9-47b9-b779-0a33887a82dc.jpg" alt="Photo of the assembled board" width="600">

## Order the PCB

You can order the bare PCB from its [PCBWay project page](https://www.pcbway.com/project/shareproject/CrossRoad_LAB_FTDI_USB_to_SERIAL__TTL_.html) and support the project, or send the Gerber file to any manufacturer.

## Related projects

| Project | Description |
| :--- | :--- |
| [MEGA 1284P](https://github.com/CrossRoadLAB/CrossRoad-LAB-MEGA-1284P) | Through-hole ATmega1284P board, easy to solder by hand |
| [MICRO 1284P](https://github.com/CrossRoadLAB/CROSSROAD-LAB-MICRO-1284P) | Compact SMD ATmega1284P board |
| [MICRO 1284P + LoRa](https://github.com/CrossRoadLAB/CROSSROAD-LAB-MICRO-1284P-LoRa) | ATmega1284P board with USB and a 433 MHz LoRa module |
| [MightyCore Programmer](https://github.com/CrossRoadLAB/MightyCore-Programmer) | Arduino Uno shield for burning the bootloader on DIP-40 chips |

## License

Released under the [GNU General Public License v3.0](LICENSE).

Designed by **CrossRoad LAB**
