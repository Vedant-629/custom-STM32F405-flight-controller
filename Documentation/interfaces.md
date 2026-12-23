# Interfaces and Connectivity

This document summarizes interfaces listed by the FeroFlyF405 reference design and their typical roles. Quantities are reference-platform specifications, not a verified pinout for this project's PCB. The project schematic and PCB files are authoritative.

## Reference interface summary

| Interface | Reference quantity | Typical purpose |
|---|---:|---|
| Timer-based outputs | 12 | ESCs and compatible timer-driven actuators |
| CAN | 1 | Compatible CAN peripherals |
| I²C | 1 | External sensors and accessories |
| UART | 3 | Receiver, GNSS, telemetry and serial devices |
| PINIO | 2 | Programmable GPIO outputs |
| Current-sense input | 1 | External current sensor |

## Timer-based outputs

The reference README describes 12 timer-based outputs. Actual capability depends on MCU alternate-function mapping, timer/channel assignment, DMA availability, firmware target configuration and the electrical output circuitry. Not all outputs necessarily support every ESC protocol.

## CAN

CAN is a differential multi-node bus for compatible peripherals. Confirm the transceiver and MCU peripheral, termination, connector pinout, bitrate, protection and firmware driver configuration. Check CAN_H, CAN_L, ground and any connector supply pin before attaching a device.

## I²C

I²C is commonly used for sensors and short-distance peripherals. Verify pull-up voltage, bus capacitance, device addresses, connector pinout and cable length. Do not assume an external connector is 5 V tolerant.

## UART

UARTs may connect receivers, GNSS modules, telemetry radios and other serial devices. For each port, verify TX/RX orientation, logic voltage, common ground, baud-rate configuration and any shared pin functions.

## PINIO / GPIO

The reference platform lists two programmable GPIO outputs. Their function depends on PCB routing and firmware configuration. Check pin electrical limits and whether an external driver is needed before controlling a load.

## Current sensing

The reference platform lists one dedicated external current-sense input. Confirm the expected signal range, scaling, ground reference and filtering from the actual schematic and firmware configuration. Do not connect a sensor based only on connector appearance.

## Connector convention

The FeroFlyF405 README states that applicable peripheral interfaces follow a Pixhawk connector/pinout convention and use JST-GH connectors, with PINIO and current-sensor connectors as exceptions.

Connector family alone does not guarantee pin compatibility. Confirm pin 1 orientation, signal order, voltage and ground before making connections.
