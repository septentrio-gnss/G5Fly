<div align="center">

<img src="Resources/Logo_G5Fly_line.png" alt="G5Fly logo" width="60%">

# G5Fly

**Open-source Septentrio GNSS boards for drones and robotics.**

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Open Source Hardware](https://img.shields.io/badge/Open%20Source-Hardware-blue.svg)](https://www.oshwa.org/definition/)
![GNSS](https://img.shields.io/badge/GNSS-Septentrio%20mosaic--G5-F28C00.svg)
![Form factor](https://img.shields.io/badge/Form%20factor-30.5%20x%2030.5%20mm-orange.svg)
![MR-MCXN-T1](https://img.shields.io/badge/NXP-MR--MCXN--T1%20compatible-0066A1.svg)
![KiCad](https://img.shields.io/badge/Made%20with-KiCad-314CB0.svg)

[Choose your variant](#choose-your-variant) •
[G5Fly STM](https://github.com/septentrio-gnss/G5Fly-STM) •
[G5Fly NXP](https://github.com/septentrio-gnss/G5Fly-NXP) •
[Common features](#common-features) •
[License](#license)

</div>

G5Fly is a family of compact GNSS boards built around the Septentrio mosaic-G5 receiver, for FPV drones, UAVs and mobile robots. It comes in two variants with different microcontrollers. Each variant has its own repository with the complete hardware design files, production files, firmware resources and documentation.

Author: <a href="https://github.com/TheophileRaimbault">Théophile Raimbault</a><br>
Contributors: <a href="https://github.com/amelaille">Amélie Hidalgo Peryllous</a>, <a href="https://github.com/robbe2000martens">Robbe Martens</a><br>
Maintainer: Septentrio GNSS GitHub user <githubuser@septentrio.com><br>
License: <a href="https://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0</a> and <a href="https://www.oshwa.org/definition/">Open Source Hardware</a><br>

<p align="center">
  <img src="Resources/flyer_g5fly.jpg" alt="G5Fly GNSS boards" width="100%">
</p>

<details>
<summary><strong>Table of contents</strong></summary>

- [Choose your variant](#choose-your-variant)
  - [Which one should I choose?](#which-one-should-i-choose)
- [Common features](#common-features)
- [Two ways to use G5Fly](#two-ways-to-use-g5fly)
- [Getting started](#getting-started)
- [Repositories](#repositories)
- [License](#license)

</details>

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

## Repositories

| Repository | Content |
|---|---|
| [G5Fly-STM](https://github.com/septentrio-gnss/G5Fly-STM) | KiCad project, production files, AP_Periph configuration and documentation of the STM32 variant |
| [G5Fly-NXP](https://github.com/septentrio-gnss/G5Fly-NXP) | KiCad project, production files, Zephyr firmware (DroneCAN GPS and compass, MR-MCXN-T1 hub application) and documentation of the NXP variant |

Each variant repository is self-contained: it holds everything needed to build, use or modify that board.

## License

The G5Fly hardware design files (schematics, PCB layouts, production files) and documentation are released under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0). See the [LICENSE](LICENSE) file for the full text.

You are free to share and adapt this design, including for commercial purposes, as long as you:
- **give appropriate credit** to Septentrio and the original authors,
- **indicate if changes were made**,
- **distribute your derivatives under the same license**.

G5Fly is open-source hardware and follows the [Open Source Hardware Definition](https://www.oshwa.org/definition/).

The firmware in the variant repositories has its own license: Apache License 2.0 for the G5Fly NXP Zephyr applications. See the LICENSE files of each repository.

<p align="right"><a href="#g5fly">Back to top ↑</a></p>