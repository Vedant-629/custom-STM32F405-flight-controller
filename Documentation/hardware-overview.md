# Hardware Overview

## 1. Purpose and scope

This document summarizes the hardware architecture used as the reference for this custom STM32F405 flight-controller PCB showcase. The reference is [FeroFlyF405 by Ozonised](https://github.com/Ozonised/FeroFlyF405).

The component and interface descriptions below are derived from the upstream reference project's published README and design files. They should not be treated as independent verification of every feature on this project's PCB. Use this project's schematic and layout as the final authority for actual routing, connectivity and component population.

## 2. Functional architecture

### Processing unit — STM32F405

The STM32F405 is the main processing device in the reference architecture. The MCU provides timers, serial peripherals, GPIO, interrupt and DMA resources used by flight-control firmware.

In a typical flight-control loop, the processor samples motion sensors, estimates vehicle attitude, executes control algorithms and generates actuator commands. Exact pin assignments, timer-channel mapping and firmware resource allocation are board-specific.

### Inertial measurement unit — ST LSM6DSL

The reference design specifies the ST LSM6DSL 6-axis IMU, integrating a 3-axis accelerometer and a 3-axis gyroscope. The accelerometer measures specific force while the gyroscope measures angular rate. These signals provide motion data for attitude estimation and stabilization.

Sensor results depend on mounting orientation, vibration, supply quality, sensor configuration, sampling rate and firmware filtering. PCB placement should follow the sensor manufacturer's layout guidance and consider mechanical coupling to the airframe.

### Barometer — Infineon DPS368

The reference design specifies the Infineon DPS368 digital barometric pressure sensor. Pressure measurements can support relative-altitude estimation and altitude-related flight modes.

Pressure sensors are affected by airflow and local pressure disturbances. Board placement, enclosure openings, protective foam and venting should therefore be considered together.

### Peripheral connectivity

The reference platform exposes serial and peripheral connectivity for receiver, GNSS, telemetry and expansion devices. The listed interfaces include UART, I²C, CAN, programmable GPIO and an external current-sense input.

Connector pin order, voltage level, protection and signal assignment must be checked in the project schematic. Never infer electrical compatibility from connector shape or naming alone.

### Timer-based outputs

The reference README lists up to 12 timer-based output channels for ESCs and compatible actuators. The usable output count and supported protocols depend on MCU pin multiplexing, timer allocation, DMA resources and firmware configuration. The count does not guarantee that all channels support every protocol simultaneously.

## 3. High-level signal flow

1. The IMU supplies acceleration and angular-rate measurements.
2. The barometer supplies pressure measurements for altitude estimation.
3. The STM32F405 samples sensors and executes the configured flight-control firmware.
4. External devices communicate through the available serial or peripheral interfaces.
5. Timer channels generate commands for ESCs or compatible actuators.

This is a functional overview, not a substitute for the electrical schematic or a board-specific firmware target.

## 4. PCB design considerations

- Keep sensor supply rails well decoupled and follow component datasheet recommendations.
- Keep switching nodes and high-current paths away from sensitive sensor and analog circuitry where practical.
- Maintain deliberate ground return paths.
- Check MCU alternate-function mapping and timer/DMA conflicts before assigning outputs.
- Verify connector pin numbering, orientation, logic voltage and protection.
- Review component clearances, heights, mounting holes and enclosure constraints.

## 5. Validation checklist

Do not describe these checks as completed unless they have actually been performed and recorded:

- Schematic/ERC and PCB/DRC review.
- Visual inspection and unpowered resistance checks.
- Current-limited first power-up and power-rail measurements.
- MCU programming/debug access.
- IMU and barometer communication checks.
- UART, I²C and CAN tests using known-safe peripherals.
- Output timer/channel tests with safe loads.
- Firmware target configuration and failsafe testing.
- Controlled ground testing before any flight test.
