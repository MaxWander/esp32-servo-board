# ESP32 servo hand controller

This hardware study documents a three-channel servo controller for a robotic hand and the pin mismatch I found while comparing its PCB design with an archived control sketch.

<img src="hardware/pcb-bottom.png" width="510" alt="Bottom-layer routing between the ESP32 footprint, three servo headers and the supply section">

[View the schematic excerpt](hardware/schematic.png) · [Inspect the PCB underside](hardware/pcb-bottom.png)

## Design and evidence

The Altium schematic shows an ESP32-DEVKITC-32D, three three-pin servo connectors, shared supply and ground nets, a jumper and capacitors of 220 µF, 100 µF and 10 µF. The separately archived Arduino sketch uses Bluetooth Low Energy, RemoteXY and ESP32Servo.

```mermaid
flowchart TD
    R["RemoteXY over BLE · archived sketch"] --> E["ESP32-DEVKITC-32D"]
    E -->|"GPIO 33"| A["Servo header 1"]
    E -->|"GPIO 25"| B["Servo header 2"]
    E -->|"GPIO 14"| C["Servo header 3"]
    P["Shared supply and ground"] --> A
    P --> B
    P --> C
```

The diagram follows the schematic. The table shows why the original channel order cannot be assumed.

| Channel | Schematic netlist | Archived sketch | Result |
| --- | ---: | ---: | --- |
| Servo 1 | GPIO 33 | GPIO 14 | Swapped with channel 3 |
| Servo 2 | GPIO 25 | GPIO 25 | Matches |
| Servo 3 | GPIO 14 | GPIO 33 | Swapped with channel 1 |

**One of three assignments agrees.** The archive does not establish which mapping the physical board used. No board-level motion test has been verified for this version.

## Inspect the design

1. Open the schematic PNG and trace pin 1 on each servo header to the corresponding ESP32 GPIO label.
2. Follow the three traces in the bottom-layer export. Account for the viewing side before comparing connector order.
3. Compare the netlist column above with the sketch assignments. Record the board revision and resolve the two outer channels before using a controller.

This is a documentation-only showcase. The two images are excerpts from the `Servohand2` Altium export. The native CAD project, component libraries and control sketch are excluded. There is no firmware build in this repository.

## What I learned

The same set of three GPIOs appears in both records. Comparing only the pin list would have missed the reversed channel order. A channel-by-channel check caught it.

- [TODO: Confirm the connector mapping on the physical PCB and record the board revision.]
- [TODO: Add an annotated board photograph and a video identifying each channel in turn.]

Source code available on request, subject to ownership and permission checks.
