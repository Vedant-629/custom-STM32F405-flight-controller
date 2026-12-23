# Reference Design, Attribution and Project Scope

## Upstream hardware reference

This project uses **FeroFlyF405** by **Ozonised** as its hardware reference:

- Repository: https://github.com/Ozonised/FeroFlyF405
- Upstream README: https://github.com/Ozonised/FeroFlyF405/blob/main/README.md

The upstream README identifies FeroFlyF405 as an open-source STM32F405 flight controller for the INAV firmware ecosystem. Its published feature list includes an LSM6DSL 6-axis IMU, DPS368 barometer, 12 timer-based output channels, CAN, I²C, three UARTs, two PINIO outputs and an external current-sense input.

The upstream repository contains its own KiCad schematic and PCB design, libraries, BOM, Gerber outputs and enclosure assets. Those remain upstream project materials.

## Correct representation of this project

This repository is a private portfolio/showcase record of a freelance PCB-design project. The reference design is used to describe the hardware platform and architecture.

When presenting this work:

- Identify FeroFlyF405 as the upstream hardware reference.
- Describe only the PCB work actually performed for this project.
- Do not imply that the upstream author contributed to or endorsed this project.
- Do not state that the board was fabricated, assembled, flight-tested or validated unless evidence exists.
- Do not present upstream schematic, PCB, BOM, Gerbers, firmware target, enclosure or images as original project deliverables.
- Clearly label reference-derived or adapted material.

## Licensing and redistribution

The upstream repository includes a LICENSE file. Before copying or redistributing upstream design files, images, libraries, enclosure models or other assets, read that license and comply with its terms, including applicable attribution and notice requirements.

A link and attribution identify the reference, but attribution alone does not grant permission to redistribute copyrighted material. Keep this repository private as requested and do not add a license to this repository unless project ownership and the freelance agreement permit it.

## Project status

The repository currently documents a PCB-design showcase. Firmware, a board-specific INAV target, manufacturing qualification, assembly evidence and flight-test results are outside the stated scope unless added later with supporting artifacts.
