# Hardware and Software Bill of Materials

## Purpose

This document lists recommended hardware and software for the ORION Engineering Labs program. The program can be completed with a modest setup, but having the right tools will make the experience smoother and more realistic.

## Critical Purchase Timing Rule

Order all Tier 1 items and all Pre-Program or Week 0 items from the Amazon purchase plan before Week 1 starts.

The ORION program assumes the intern can begin Week 1 with a safe prototyping setup, a breadboard, basic components, and a multimeter already available.

If shipping may be slow, plan at least 5 to 10 days ahead.

## Budget tiers

### Tier 1 — Essential Setup

This tier is enough to complete most core activities.

| Item | Purpose |
|---|---|
| ESP32 development board | Wi-Fi enabled microcontroller for embedded and IoT labs |
| Arduino Uno or compatible kit | Beginner-friendly microcontroller platform |
| Breadboard kit | Rapid circuit prototyping |
| Jumper wires | Wiring components |
| Resistor assortment | Current limiting and basic circuits |
| LED assortment | Visual indicators and basic output |
| Push buttons | Digital input experiments |
| Potentiometer | Analog input experiments |
| DHT22 or DHT11 sensor | Temperature and humidity measurement |
| HC-SR04 ultrasonic sensor | Distance measurement |
| MPU6050 IMU | Motion and acceleration sensing |
| Servo motor | Basic actuation and control |
| Small DC motor and driver module | Motor control experiments |
| Multimeter | Voltage, continuity, and basic measurement |
| USB cables | Programming and power |

### Tier 2 — Recommended Setup

Adds better debugging and integration capability.

| Item | Purpose |
|---|---|
| Raspberry Pi | Optional local server, dashboard, or edge computer |
| Relay module | Low-voltage switching demonstrations |
| Current sensor module | Power or energy monitoring experiments |
| Small robot car chassis | Robotics and mobile platform experiments |
| Soldering iron kit | Permanent or semi-permanent circuit assembly |
| Heat shrink and wire kit | Cleaner wiring and reliability |
| USB logic analyzer | Digital signal debugging |

### Tier 3 — Advanced Setup

Useful for deeper exploration but not required.

| Item | Purpose |
|---|---|
| USB oscilloscope | Signal visualization and waveform analysis |
| Bench power supply | Controlled power experiments |
| Additional sensor kit | More design options |
| 3D printed enclosures or project boxes | Mechanical packaging and presentation |

## Software stack

All recommended software is free or has a free tier.

| Software | Purpose |
|---|---|
| Visual Studio Code | Main code editor |
| Arduino IDE | Beginner-friendly firmware development |
| PlatformIO | More professional embedded development workflow |
| Python | Data logging, scripts, analysis, and dashboards |
| Git | Version control |
| GitHub | Portfolio and code hosting |
| KiCad | Circuit schematics and PCB design exploration |
| Draw.io / diagrams.net | Architecture and wiring diagrams |
| Markdown editor | Engineering documentation |

## Recommended purchase approach

Start with Tier 1 and add Tier 2 only after the student has completed the first two weeks. This avoids buying too much hardware before the student understands what will be used.

Use the detailed weekly purchasing sequence in:

```text
ORION_Amazon_Weekly_Purchase_List/README.md
ORION_Amazon_Weekly_Purchase_List/ORION_Weekly_Amazon_Purchase_List.md
```

That guide is the logistics companion to this BOM.

## Hardware selection principles

When choosing parts, prioritize:

- Widely supported components.
- Good documentation and example code.
- Safe low-voltage operation.
- Components that can be reused across multiple weeks.
- Parts that support a capstone project.

## Safety note

The program should stay in the low-voltage learning range. Avoid mains AC power, high-current batteries, exposed high-voltage circuits, or unsafe mechanical builds unless supervised by a qualified person.

## Closing Mentor Note

The best beginner lab is not the one with the most hardware.

It is the one with the right hardware, purchased early enough, organized clearly, and used repeatedly across multiple weeks.
