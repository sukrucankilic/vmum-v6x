# VMUM-V6X: Vehicle Management Unit Module

Pixhawk FMUv6X and PX4 compatible flight/vehicle controller module for aerial (UAV), surface (USV) and ground (UGV) vehicles. It plugs into a Pixhawk Autopilot Bus (PAB) baseboard.

| Top | Bottom |
|:---:|:---:|
| ![Top side](docs/images/board-top.png) | ![Bottom side](docs/images/board-bottom.png) |

[Schematic (PDF)](docs/schematic.pdf)

## Features

| Block | Part |
|---|---|
| MCU | STM32H753IIK6, UFBGA-201 |
| IMU | ICM-42670-P |
| Barometer | ICP-20100 |
| Secure element | NXP SE050C |
| FRAM | FM25V02A, 256 Kbit |
| Storage | microSD card socket |
| Peripheral supplies | 5 × LP5907 3.3 V LDOs: four sensor rails and the microSD card |
| Main supply | TLV767 3.3 V LDO, from the 5 V input |

### Connectors

| Ref. | Connector | Purpose |
|---|---|---|
| J5 | Hirose DF40C-100DP | Pixhawk Autopilot Bus X1 |
| J6 | Hirose DF40C-50DP | Pixhawk Autopilot Bus X2 |
| J3 | Hirose BM20B, 34-pin | Flex cable to a separate IMU board (IMU 2, IMU 3, barometer 1, magnetometer) |
| J1 | JST BM08B-SURS-TF, 8-pin | MCU trace (TRACECLK, TRACED0-3) |
| J4 | Molex 503398-1892 | microSD card |

### Board

- 36 × 29 mm, 8 copper layers, 1.6 mm thick
- HDI: microvias and buried vias
- 0402 passives, components on both sides

## Repository layout

```
docs/                       Schematic PDF and board images
hardware/                   KiCad project
├── vmum-v6x.kicad_pro      Open this file
├── vmum-v6x.kicad_sch      Top-level schematic
├── 01_pab_x1.kicad_sch     Pixhawk Autopilot Bus X1
├── 02_pab_x2.kicad_sch     Pixhawk Autopilot Bus X2
├── 03_mcu.kicad_sch        MCU and IOs
├── 04_sensors.kicad_sch    Sensors, secure element, IMU connector
├── 05_power.kicad_sch      Power management
├── 06_memory.kicad_sch     FRAM and microSD
├── 07_mechanical.kicad_sch Mounting holes and fiducials
├── vmum-v6x.kicad_pcb      PCB layout
├── vmum-v6x.kicad_dru      Custom design rules
└── lib/                    Project symbols, footprints and 3D models
```

## Opening the project

Use **KiCad 10** or newer and open `hardware/vmum-v6x.kicad_pro`. The project library uses paths relative to the project, so no library setup is needed. The standard KiCad libraries must be installed.

## License

The hardware design is licensed under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (`CERN-OHL-P-2.0`).

Pixhawk is a trademark of its respective owner. This is an independent personal project and is not affiliated with or endorsed by Pixhawk, PX4 or the Dronecode Foundation.
