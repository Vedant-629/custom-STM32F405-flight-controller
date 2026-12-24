# Custom STM32F405 Flight Controller — PCB Design

## Overview

This repository documents a custom flight-controller PCB developed as a freelance hardware-design project. The board is based on the **FeroFlyF405** hardware platform by [Ozonised](https://github.com/Ozonised/FeroFlyF405), which is used here as the reference for the hardware architecture and component selection.

The reference platform is an STM32F405-based flight controller designed around an inertial measurement unit, a barometric pressure sensor, multiple peripheral interfaces, and timer-based motor/servo outputs. This repository is a project showcase and design record; it is not a claim that the reference board's original files or firmware were authored as part of this project.

## Reference hardware platform

The component and interface summary below describes the FeroFlyF405 reference design. Confirm the exact implementation on this project PCB against its own schematic and layout files.

| Subsystem | Reference implementation |
|---|---|
| Main MCU | STM32F405 |
| IMU | ST LSM6DSL 6-axis accelerometer and gyroscope |
| Barometer | Infineon DPS368 |
| Firmware ecosystem | INAV (reference platform) |
| Timer-based outputs | Up to 12 reference channels; timer/DMA allocation and firmware support apply |
| CAN | 1 interface |
| I²C | 1 external sensor/peripheral interface |
| UART | 3 serial interfaces |
| Programmable GPIO | 2 PINIO outputs |
| Current sensing | Dedicated external current-sense input |
| Connector convention | Pixhawk-style applicable peripheral pinout and JST-GH connectors, with exceptions |

## Design focus

The hardware architecture provides a useful reference for a flight-controller PCB:

- Integration of an STM32F405 processing platform.
- Placement and routing considerations for inertial and pressure sensors.
- Power-distribution and supply-decoupling considerations.
- Serial, I²C and CAN connectivity for external peripherals.
- Timer-capable output connectivity for ESCs and compatible actuators.
- PCB manufacturability and hardware documentation.

These bullets describe the design context, not completed validation. Implementation details should be confirmed from the actual project design files.

## Repository contents

```text
.
├── .gitignore
├── LICENSE
├── NOTICE.md
├── 405-main/
│   ├── 405.kicad_pro
│   ├── 405.kicad_pcb
│   ├── 405.kicad_sch
│   ├── MCU.kicad_sch
│   ├── IMUs.kicad_sch
│   ├── Power.kicad_sch
│   ├── Peripherals.kicad_sch
│   ├── IO.kicad_sch
│   ├── IO1.kicad_sch
│   ├── IO2.kicad_sch
│   ├── peripherals 2.kicad_sch
│   └── Lib/
├── Hardware/
│   ├── PCB_Layout/          # Layer and board-outline SVG exports
│   └── Schematic/
│       └── 405.pdf
├── Images/
│   ├── FC_PCB_3D_1.png
│   ├── PCB_Layout.png
│   └── PC_PCB_3D_2.png
├── Documentation/
└── Documentation/
    ├── hardware-overview.md
    ├── interfaces.md
    ├── power-and-layout.md
    └── reference-and-attribution.md
```

The KiCad project, hierarchical schematic sheets, local symbol/footprint libraries, PCB layout, schematic PDF, and render images are included. The local KiCad preferences file is intentionally excluded because it stores workstation-specific UI state.

### Design previews

![Flight controller 3D render](Images/FC_PCB_3D_1.png)

![Flight controller PCB layout](Images/PCB_Layout.png)

![Flight controller 3D render — alternate view](Images/PC_PCB_3D_2.png)

[Open the schematic PDF](Hardware/Schematic/405.pdf).



## Documentation

- [Hardware overview](Documentation/hardware-overview.md)
- [Interfaces and connectivity](Documentation/interfaces.md)
- [Power architecture and PCB layout](Documentation/power-and-layout.md)
- [Reference design, attribution and scope](Documentation/reference-and-attribution.md)

## Reference design and attribution

This project uses **[FeroFlyF405 by Ozonised](https://github.com/Ozonised/FeroFlyF405)** as its hardware reference. The upstream README describes its STM32F405 platform, LSM6DSL IMU, DPS368 barometer, INAV firmware ecosystem, timer-based outputs, CAN, I²C, UART, PINIO and current sensing.

The upstream project remains the work of its respective author(s). This repository is a separate project record and should not be interpreted as an official FeroFlyF405 fork or endorsement. See [reference and attribution](Documentation/reference-and-attribution.md).

## Project status and limitations

This is a **PCB-design showcase**. It does not include flight-controller firmware, a board-specific INAV target, flight-test results, production qualification or safety certification unless such artifacts are explicitly added later.

A connector label or nominal interface count does not by itself establish pin compatibility, timer allocation, electrical limits or firmware support. Verify the actual schematic, PCB revision, BOM, MCU pin mapping and firmware target before connecting hardware.

## License

The hardware design files are distributed under the CERN Open Hardware Licence Version 2 — Permissive (CERN-OHL-P), included in [LICENSE](LICENSE). This repository identifies FeroFlyF405 by Ozonised as the upstream hardware reference; retain applicable notices when using or redistributing covered design files. See [reference and attribution](Documentation/reference-and-attribution.md) for scope.

## Safety

Flight controllers are used in systems with moving propellers and high-energy batteries. An unverified PCB should not be used to operate a vehicle. Perform electrical inspection, current-limited power-up, sensor and communications checks, failsafe verification and controlled testing before any propeller installation or flight operation.
