# Power Architecture and PCB Layout Considerations

## Scope

This note provides a design-review framework for the flight-controller PCB. It is not a substitute for the board's actual power schematic. Consult the project schematic to establish exact regulator ICs, input range, rail sequencing, protection devices, connector assignments and current limits.

The FeroFlyF405 reference repository contains a dedicated power schematic sheet. Its values and implementation must not be assumed to be identical to this project's board.

## Power-tree record

Document the following from the actual project schematic:

| Item | Details to record |
|---|---|
| Main input | Connector, nominal voltage, absolute maximum and polarity |
| Reverse-polarity protection | Topology and component ratings, if fitted |
| Transient protection | TVS or other protection, if fitted |
| Primary conversion | Regulator IC, input/output range and current rating |
| Logic rails | Rail names, voltages, sources and load budgets |
| Sensor rails | Supply voltage and noise requirements |
| USB/debug supply | Power-path isolation or backfeed protection |
| Current sensing | Input range, scaling and filtering |

Do not copy rail voltages or regulator part numbers from another board without checking the actual schematic.

## Switching-regulator placement

- Place input bypass capacitors close to regulator input and power-ground pins.
- Keep high-di/dt switching loops compact.
- Follow the regulator manufacturer's recommended layout and feedback routing.
- Keep switch nodes away from sensor inputs, clock nets and high-impedance analog signals.
- Provide appropriate copper area and thermal paths for components dissipating significant power.

## Sensor layout

The IMU is sensitive to vibration and electrical noise. Consider a mechanically sensible location, a clean and decoupled supply, short communication/interrupt routes, and separation from switching nodes and high-current paths. Document the sensor's orientation relative to the board axes.

The barometer requires pressure access and careful airflow management. Enclosure openings, foam and mounting arrangement can affect pressure readings.

## Grounding and return currents

Use a deliberate ground strategy. High-current switching and actuator-return currents should not create avoidable voltage drops or noise in sensor reference paths. Review ground-plane continuity and return paths in the PCB layout.

## Bring-up checklist

1. Inspect for solder bridges, polarity errors and component orientation.
2. With power disconnected, check input-to-ground and rail-to-ground resistance.
3. Use a current-limited bench supply for first power-up.
4. Measure each rail at regulator outputs and representative loads.
5. Check regulator temperature and abnormal current draw.
6. Verify MCU reset, clock and programming interface.
7. Verify IMU and barometer communication.
8. Test external interfaces using known-safe peripherals and correct logic levels.

Record measured values, test setup and board revision before claiming that any rail or interface has passed validation.
