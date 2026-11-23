# G5Fly

<img src="Resources/Logo_G5Fly_line.png" alt="G5Fly logo" width="60%">

Open-source GNSS navigation board for drones and robotics.

G5Fly is a compact board built around the Septentrio Mosaic-G5 GNSS module, designed for lightweight UAV, robotics, and navigation projects. It is available in two microcontroller variants, each maintained in its own repository with the complete hardware design files, firmware resources, and documentation.

Author: <a href="https://github.com/TheophileRaimbault">Théophile Raimbault</a><br>
Contributors: <a href="https://github.com/amelaille">Amélie Hidalgo Peryllous</a><br>
Maintainer: Septentrio GNSS GitHub user <githubuser@septentrio.com><br>
License: <a href="https://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0</a> and <a href="https://www.oshwa.org/definition/">Open Source Hardware</a><br>

<img src="Resources/flyer_g5fly.jpg" width="100%"><br>

## Choose your variant

G5Fly is available in two variants. Both share the same Septentrio Mosaic-G5 GNSS core, the same form factor, and can be used either with the [NXP MCXN T1 hub](https://github.com/NXP-Robotics/mr_mcxn_t1_hub) or as a DroneCAN node. They differ by their microcontroller and software ecosystem.

| | G5Fly NXP | G5Fly STM |
|---|---|---|
| **Microcontroller** | NXP MCXA154 | STM32G473 |
| **Software ecosystem** | [Zephyr Project](https://www.zephyrproject.org/) | ArduPilot AP_Periph (configuration provided) |
| **NXP MCXN T1 hub** | ✓ | ✓ |
| **DroneCAN** | ✓ | ✓ |
| **Repository** | [G5Fly-NXP](https://github.com/septentrio-gnss/G5Fly-NXP-dev) | [G5Fly-STM](https://github.com/septentrio-gnss/G5Fly-STM-dev) |

**Which one should I choose?**

Both variants cover the same use cases and share the same hardware format, so the choice mostly depends on your software ecosystem:
- Choose **G5Fly NXP** if you want to develop your own firmware with Zephyr and the NXP MCX ecosystem.
- Choose **G5Fly STM** if you work with the ArduPilot ecosystem and want a ready-to-use AP_Periph DroneCAN configuration.

Each variant repository is self-contained: it holds the KiCad project, production files, schematics, and the documentation needed to build, use, or modify that board.

## Common features

Both variants share the same GNSS core and form factor:

- Septentrio Mosaic-G5 GNSS receiver
- 30.5 x 40 mm board, stackable on the NXP MCXN T1 hub (mezzanine connector)
- Breakaway section: the board can be cut down to a standard 30.5 x 30.5 mm FPV mounting pattern
- USB and external 5 V power options
- DroneCAN, TTL serial and I2C interfaces
- Reset input and status LEDs
- Selectable 3.3 V or 5 V active antenna power (jumper `JP1`)

## Getting started

1. Pick the variant that matches your platform and software ecosystem using the table above.
2. Open the corresponding repository and follow its `README.md`.
3. If you want to design a custom derivative, read the `DESIGN.md` file of the variant.

## License

The G5Fly hardware design files (schematics, PCB layouts, production files) and documentation are released under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0). See the [LICENSE](LICENSE) file for the full text.

You are free to share and adapt this design, including for commercial purposes, as long as you:
- **give appropriate credit** to Septentrio and the original authors,
- **indicate if changes were made**,
- **distribute your derivatives under the same license**.

G5Fly is open-source hardware and follows the [Open Source Hardware Definition](https://www.oshwa.org/definition/).

<img src="https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg"> <img src="https://img.shields.io/badge/Open%20Source-Hardware-blue.svg">