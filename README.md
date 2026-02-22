# Micromouse ESP32 — PCB Design

> Custom 2-layer PCB for an autonomous maze-solving Micromouse robot, designed in KiCad.

![KiCad](https://img.shields.io/badge/EDA-KiCad%209.0-blue?logo=kicad&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Board Layers](https://img.shields.io/badge/Layers-2-orange)
![Status](https://img.shields.io/badge/Status-Fabrication%20Ready-brightgreen)

---

## PCB Preview

<p align="center">
  <img src="images/pcb-front.png" alt="PCB Front — Component Placement" width="48%"/>
  &nbsp;&nbsp;
  <img src="images/pcb-back.png" alt="PCB Back — Copper Routing" width="48%"/>
</p>
<p align="center">
  <em>Left: Front side (component placement & silkscreen) &nbsp;|&nbsp; Right: Back copper layer</em>
</p>

---

## Overview

This repository contains the **fabrication-ready Gerber and drill files** for a Micromouse PCB built around the **ESP32** microcontroller. The board is designed as a self-learning project to build an autonomous maze-solving robot from scratch — covering schematic design, PCB layout, and manufacturing output generation.

### Key Specifications

| Parameter | Value |
|---|---|
| **Board Dimensions** | 120.18 mm × 100.05 mm |
| **Layer Count** | 2 (Front Copper + Back Copper) |
| **Board Thickness** | 1.6 mm |
| **Substrate Material** | FR4 |
| **Copper Thickness** | 0.035 mm (1 oz) |
| **Min Track Width** | 0.2 mm |
| **Min Clearance** | 0.2 mm |
| **Plated Holes** | 171 |
| **Non-Plated Holes** | 4 |
| **Mounting Holes** | 4 × M2 + 2 × 4.5 mm |
| **EDA Software** | KiCad 9.0.2 |

---

## Components

| Reference | Component | Function |
|---|---|---|
| U3 | **ESP32** | Main microcontroller — Wi-Fi/BLE for telemetry & debugging |
| U2 | **MPU6050** | 6-axis IMU (accelerometer + gyroscope) for orientation sensing |
| U1 | **CP2102** | USB-to-UART bridge for programming & serial communication |
| U4, U5, U6 | **LM358** (×3) | Dual op-amps for IR sensor signal conditioning |
| J1 | **Motor A connector** | Left motor interface |
| J6 | **Motor B connector** | Right motor interface |
| J3 | **VBAT** connector | Battery power input |
| J4, J5 | **Sensor connectors** | Left IR & Right IR sensor headers |
| R1–R10 | Resistors | Pull-ups, voltage dividers, current limiting |
| C1–C11 | Capacitors | Decoupling & filtering |
| — | 4 × M2 mounting holes | Mechanical chassis attachment |

---

## Repository Structure

```
.
├── fabrication/                              # Manufacturing output files
│   ├── micromouse-esp32-F_Cu.gbr            # Front copper layer
│   ├── micromouse-esp32-B_Cu.gbr            # Back copper layer
│   ├── micromouse-esp32-F_Silkscreen.gbr    # Front silkscreen
│   ├── micromouse-esp32-B_Silkscreen.gbr    # Back silkscreen
│   ├── micromouse-esp32-Edge_Cuts.gbr       # Board outline
│   ├── micromouse-esp32-drl_map.gbr         # Drill map
│   ├── micromouse-esp32.drl                 # NC drill file
│   ├── micromouse-esp32-drl.rpt             # Drill report
│   └── micromouse-esp32-job.gbrjob          # Gerber job file
├── images/                                  # PCB renders
│   ├── pcb-front.png                        # Front side render
│   └── pcb-back.png                         # Back side render
├── .gitignore
├── LICENSE
└── README.md
```

---

## Fabrication

The `fabrication/` directory contains all files needed to manufacture the PCB. Upload directly to any PCB fabrication house:

| Manufacturer | Link | Notes |
|---|---|---|
| **JLCPCB** | [jlcpcb.com](https://jlcpcb.com/) | Zip `fabrication/` and upload — fast & affordable |
| **PCBWay** | [pcbway.com](https://www.pcbway.com/) | Same zip upload process |
| **OSH Park** | [oshpark.com](https://oshpark.com/) | US-based, purple boards |

### Quick Steps

1. **Zip** the entire `fabrication/` folder
2. **Upload** to your preferred PCB manufacturer
3. Verify the board preview matches the renders above
4. Select **2-layer**, **1.6 mm thickness**, **FR4** during ordering
5. Recommended: **HASL (lead-free)** surface finish

---

## Design Highlights

- **ESP32-based architecture** — Wi-Fi + Bluetooth connectivity for real-time telemetry, OTA updates, and remote debugging during maze-solving runs
- **MPU6050 IMU integration** — 6-axis motion sensing for dead reckoning and orientation tracking in the maze
- **Triple LM358 op-amp stage** — Dedicated analog signal conditioning for left, right, and front IR distance sensors
- **CP2102 USB-UART bridge** — On-board USB programming without external adapters
- **Dual motor interface** — Separate connectors for left and right drive motors with clean routing
- **Compact 2-layer design** — Optimized routing on a standard 2-layer stackup to keep manufacturing costs low
- **4× M2 mounting holes** — Secure mechanical attachment to the robot chassis

---

## Layer Stackup

```
┌─────────────────────┐
│   Top Silk Screen    │  Legend
├─────────────────────┤
│   F.Cu (Front)       │  0.035 mm copper
├─────────────────────┤
│   FR4 Dielectric     │  1.53 mm
├─────────────────────┤
│   B.Cu (Back)        │  0.035 mm copper
├─────────────────────┤
│   Bottom Silk Screen │  Legend
└─────────────────────┘
```

---

## Tools Used

- **[KiCad 9.0](https://www.kicad.org/)** — Open-source Electronics Design Automation (EDA) suite
- **Pcbnew** — PCB layout editor (part of KiCad)

---

## About the Micromouse Project

[Micromouse](https://en.wikipedia.org/wiki/Micromouse) is a robotics competition where a small autonomous robot navigates and solves a maze in the shortest time possible. This PCB serves as the main control board, integrating the microcontroller, IMU, motor interfaces, sensor conditioning, and power management needed for autonomous navigation.

This project was built as a self-learning exercise in:
- **PCB Design** — Schematic capture, component placement, trace routing, and DFM (Design for Manufacturability)
- **Embedded Systems** — ESP32 firmware development for real-time motor control and sensor processing
- **Robotics** — Sensor fusion, PID control, flood-fill path planning, and maze-solving algorithms

---

## Author

**Sarthak Joshi**
- GitHub: [@CaffeinatedBug](https://github.com/CaffeinatedBug)

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
