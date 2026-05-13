# System Architecture Document Template

## Purpose

Use this document when the project is large enough that a reviewer needs more than a wiring note or README paragraph to understand the system.

The architecture document should help another person understand the major blocks, the interfaces between them, the data flow, and the most important design decisions.

## Scope Guidance

For most ORION projects, keep the architecture document focused on:

- 3 to 7 major system blocks
- the most important interfaces
- the flow of data or control
- the design tradeoffs that mattered

## Project name

## Problem statement

What problem does this system solve?

## System goal

What should the system accomplish?

## Users or stakeholders

Who would use or care about this system?

## Requirements

| ID | Requirement | Priority | Verification method |
|---|---|---|---|
| R-001 |  | High/Medium/Low |  |

## High-level architecture

Describe the main system blocks.

Example blocks:

- Sensor subsystem
- Microcontroller subsystem
- Actuator subsystem
- Communication subsystem
- Dashboard or output subsystem
- Power subsystem

## Data flow

Explain how information moves through the system.

Include:

- where data starts
- how often it is read
- where it is processed
- where it is stored or displayed
- what action happens next

## Hardware architecture

List the hardware components and how they connect.

## Software or firmware architecture

Explain major functions, files, libraries, and logic.

## Interfaces

| Interface | Source | Destination | Data or signal | Notes |
|---|---|---|---|---|
|  |  |  |  |  |

## Design tradeoffs

Explain alternatives considered and why the final approach was selected.

## Risks and limitations

| Risk | Impact | Mitigation |
|---|---|---|
|  |  |  |

## Future improvements

List realistic next improvements.

## Filled Example — Week 4 Environmental Monitor Data Flow

```text
BME280 sensor → ESP32 reads data every 5 seconds → firmware checks threshold → OLED display updates immediately → serial data sent to Python logger → CSV file saved for later charting
```

This example is enough for an early ORION project because it shows source, timing, processing, output, and logging without pretending the system is larger than it is.
