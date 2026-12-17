<a name="readme-top"></a>
<div align="center">

<img src="Resources/marketing-flyer.jpg" alt="G5Fly: precise GNSS boards for drones and robotics, stackable on the NXP MR-MCXN-T1 hub or any 30.5 x 30.5 mm flight controller, in two variants (STM and NXP)" width="100%">

**Open-source Septentrio GNSS boards for drones and robotics.**

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Open Source Hardware](https://img.shields.io/badge/Open%20Source-Hardware-blue.svg)](https://www.oshwa.org/definition/)
![GNSS](https://img.shields.io/badge/GNSS-Septentrio%20mosaic--G5-F28C00.svg)
![Form factor](https://img.shields.io/badge/Form%20factor-30.5%20x%2030.5%20mm-orange.svg)
![MR-MCXN-T1](https://img.shields.io/badge/NXP-MR--MCXN--T1%20compatible-0066A1.svg)
![KiCad](https://img.shields.io/badge/Made%20with-KiCad-314CB0.svg)

</div>

G5Fly is a family of compact GNSS boards built around the Septentrio mosaic-G5 receiver, for FPV drones, UAVs and mobile robots. It comes in two variants with different microcontrollers. Each variant has its own repository with the complete hardware design files, production files, firmware resources and documentation.

Author: <a href="https://github.com/TheophileRaimbault">Théophile Raimbault</a><br>
Contributors: <a href="https://github.com/amelaille">Amélie Hidalgo Peryllous</a>, <a href="https://github.com/robbe2000martens">Robbe Martens</a><br>
Maintainer: Septentrio GNSS GitHub user <githubuser@septentrio.com><br>
License: <a href="https://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0</a> and <a href="https://www.oshwa.org/definition/">Open Source Hardware</a><br>

<details open>
<summary><strong>Table of contents</strong></summary>

- [About the project](#about-the-project)
  - [What is G5Fly?](#what-is-g5fly)
  - [What is a mosaic-G5 module?](#what-is-a-mosaic-g5-module)
  - [Who is Septentrio?](#who-is-septentrio)
  - [Who is NXP?](#who-is-nxp)
  - [Who is STMicroelectronics?](#who-is-stmicroelectronics)
- [Choose your variant](#choose-your-variant)
  - [Which one should I choose?](#which-one-should-i-choose)
- [Common features](#common-features)
- [Two ways to use G5Fly](#two-ways-to-use-g5fly)
- [Getting started](#getting-started)
- [Deliverables](#deliverables)
- [License](#license)

</details>

## About the project

### What is G5Fly?

G5Fly is a family of open-source GNSS boards that brings Septentrio's high-precision positioning to drones and mobile robots. Each board combines a Septentrio mosaic-G5 receiver with a microcontroller on a compact board that fits a standard 30.5 x 30.5 mm FPV stack and stacks on the NXP MR-MCXN-T1 hub. The goal is to make it easy to prototype with the mosaic-G5 and to integrate it into the drone and robotics ecosystems.

### What is a mosaic-G5 module?

The [mosaic-G5](https://www.septentrio.com/en/products/gnss-receivers/gnss-receiver-modules) is a compact GNSS receiver module from Septentrio, engineered for high reliability and precise positioning. It tracks all major GNSS constellations (GPS, Galileo, GLONASS, BeiDou) on multiple frequency bands, providing accurate positions while keeping power consumption low.

Several versions of the mosaic-G5 exist for different applications. The G5Fly prototypes are built with a mosaic-G5 P6.

| Features | [mosaic-G5 P1](https://www.septentrio.com/en/products/gnss-receivers/gnss-receiver-modules/mosaic-g5-p1) | [mosaic-G5 P3](https://www.septentrio.com/en/products/gnss-receivers/gnss-receiver-modules/mosaic-G5-P3) | [mosaic-G5 P3H](https://www.septentrio.com/en/products/gnss-receivers/gnss-receiver-modules/mosaic-G5-P3H) | [mosaic-G5 P6](https://www.septentrio.com/en/products/gnss-receivers/gnss-receiver-modules/mosaic-G5-P6) | [mosaic-G5 P8](https://www.septentrio.com/en/products/gnss-receivers/gnss-receiver-modules/mosaic-g5-p8) |
|---|---|---|---|---|---|
| Functionality | High-precision positioning | High-precision positioning | High-precision positioning + heading | High-precision positioning + heading | High-precision positioning + heading with top resilience |
| Use cases | Robotics (e.g. robotic mowers), GIS devices | UAV, commercial mowers, industrial robotics, survey, marine navigation | Marine navigation, machine control, autonomous vehicles, survey | Autonomous vehicles, marine navigation, machine control, survey | Defense, high-end autonomous systems, robotics, marine navigation, survey, machine control |
| GNSS bands | Triple-band | Quad-band | Quad-band | Quad-band | Quad-band |
| RTK support | Yes | Yes | Yes | Yes | Yes |
| Dual antenna | No | No | Yes | Yes | Yes |
| Heading | No | No | Yes | Yes | Yes |
| Anti-jamming and anti-spoofing (AIM+) | Basic | Advanced | Advanced | Premium | Ultra (unique top resilience) |

### Who is Septentrio?

[Septentrio](https://web.septentrio.com/GH-SSN-home) designs, manufactures and sells high-precision, multi-frequency GNSS receivers for demanding applications. Its receivers are used in many industries: UAVs, robotics, automotive, marine, construction, machine control, precision agriculture, surveying, mapping and scientific research. They deliver positioning down to centimeter level and are designed to keep performing in challenging environments.

Septentrio's technology combines advanced GNSS signal processing with [AIM+ (Advanced Interference Monitoring and Mitigation)](https://www.septentrio.com/en/learn-more/advanced-positioning-technology/aim-anti-jamming-protection), which protects your application against jamming (RF interference) and spoofing (malicious attacks).

### Who is NXP?

[NXP Semiconductors](https://www.nxp.com/) is a global semiconductor company that provides microcontrollers, processors and connectivity solutions for the automotive, industrial and IoT markets. NXP is a partner of Septentrio. Its Mobile Robotics program provides open reference designs such as the MR-MCXN-T1 hub, and its MCX microcontroller family includes the MCXA154 used on G5Fly NXP.

### Who is STMicroelectronics?

[STMicroelectronics](https://www.st.com/) is a global semiconductor company. Its STM32 microcontrollers are among the most widely used in drone flight controllers and peripherals, and they are natively supported by ArduPilot. G5Fly STM uses an STM32G473 to run ArduPilot AP_Periph.

## Choose your variant

Both variants share the same Septentrio mosaic-G5 GNSS core and the same board format. They differ by their microcontroller, their software ecosystem and their main use case.

| | [G5Fly STM](https://github.com/septentrio-gnss/G5Fly-STM) | [G5Fly NXP](https://github.com/septentrio-gnss/G5Fly-NXP) |
|---|---|---|
| **Made for** | FPV drones and ArduPilot vehicles | NXP mobile robotics and FPV drones |
| **Microcontroller** | STM32G473 | NXP MCXA154 |
| **Software** | ArduPilot AP_Periph (configuration provided) | [Zephyr](https://www.zephyrproject.org/) applications provided (DroneCAN GPS and compass, MR-MCXN-T1 hub), easy to extend |
| **DroneCAN node** | Ready to use with ArduPilot | GPS and compass, Zephyr firmware provided |
| **NXP MR-MCXN-T1 hub** | Compatible (DF40 connector) | Compatible, with a Zephyr application for the hub (NMEA, PPS, Event A) |
| **Magnetometer** | LIS2MDL | BMM350 |
| **Hardware status** | v1 validated | v1 validated |

### Which one should I choose?

- Choose **G5Fly STM** if you fly ArduPilot and want a full-featured DroneCAN GNSS node: flash AP_Periph, wire it to your flight controller and fly.
- Choose **G5Fly NXP** if you build on the NXP MR-MCXN-T1 hub, or want a simple open Zephyr firmware (DroneCAN GPS and compass) that you can read and extend in the NXP MCX ecosystem.

## Common features

Both variants share the same GNSS core and form factor:

- Septentrio mosaic-G5 multi-constellation, multi-frequency GNSS receiver
- Dual MMCX antenna connectors (MAIN / AUX)
- 30.5 x 40 mm mounting pattern, with a removable V-cut section for the standard 30.5 x 30.5 mm FPV mounting pattern
- DF40 board-to-board connector to stack on the NXP MR-MCXN-T1 hub
- TJA1462 CAN transceiver for DroneCAN / CAN
- JST-GH connectors for CAN, GNSS UART, I2C and PPS / event
- USB-C and external 5 V power
- Selectable 3.3 V or 5 V active antenna power (jumper `JP1`)
- Reset button and status LEDs
- 6-layer PCB designed in KiCad, with production files ready for JLCPCB

## Two ways to use G5Fly

**On an FPV drone**: the board mounts in a standard 30.5 x 30.5 mm FPV stack and connects to the flight controller over DroneCAN or UART.

**On the NXP MR-MCXN-T1 hub**: the MR-MCXN-T1 is the sensor and I/O node reference design of the NXP Mobile Robotics family. G5Fly stacks on it through the DF40 connector, which carries the GNSS UART, the PPS and event signals, and the 5 V supply from the hub. See the [MR-MCXN-T1 hub repository](https://github.com/NXP-Robotics/mr_mcxn_t1_hub).

## Getting started

1. Pick the variant that matches your platform and software ecosystem using the table above.
2. Open the corresponding repository and follow its `README.md`.
3. To design a custom derivative, read the `DESIGN.md` file of the variant.

## Deliverables

Each variant repository is self-contained: it holds everything needed to build, use or modify that board. The full list of files is in the *Deliverables* section of each repository.

| Deliverable | [G5Fly-STM](https://github.com/septentrio-gnss/G5Fly-STM) | [G5Fly-NXP](https://github.com/septentrio-gnss/G5Fly-NXP) |
|---|---|---|
| KiCad project (schematic, layout, libraries, 3D models) | Yes | Yes |
| Schematic in PDF | Yes | Yes |
| Production files for JLCPCB (Gerbers, BOM, CPL) | Yes | Yes |
| Firmware | ArduPilot AP_Periph configuration | Zephyr applications (DroneCAN GPS and compass, MR-MCXN-T1 hub) |
| Design, production and firmware guides | Yes | Yes |
| MR-MCXN-T1 integration slides | Yes | Yes |

## License

The G5Fly hardware design files (schematics, PCB layouts, production files) and documentation are released under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0). See the [LICENSE](LICENSE) file for the full text.

You are free to share and adapt this design, including for commercial purposes, as long as you:
- **give appropriate credit** to Septentrio and the original authors,
- **indicate if changes were made**,
- **distribute your derivatives under the same license**.

G5Fly is open-source hardware and follows the [Open Source Hardware Definition](https://www.oshwa.org/definition/).

The firmware in the variant repositories has its own license: Apache License 2.0 for the G5Fly NXP Zephyr applications. See the LICENSE files of each repository.

<p align="right"><a href="#readme-top">Back to top ↑</a></p>