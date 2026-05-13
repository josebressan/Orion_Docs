# Lab 01 — LED Status Controller

# Main Lab — LED Status Controller

## Lab objective

Build a two-LED microcontroller status controller and document it as professional engineering work.

## System requirements

1. Control at least two LEDs.
2. LED 1 must blink at a fixed interval.
3. LED 2 must blink at a different interval.
4. Each LED must use its own resistor.
5. Code must use meaningful variable names and comments.
6. Timing values must be modified and observed.
7. At least five voltage measurements must be recorded.
8. Circuit diagram must include pin numbers, resistors, LEDs, and GND.
9. Breadboard photo must be included.
10. At least one troubleshooting item must be documented.
11. Repository must include README, source code, evidence, test logs, and weekly report.

## Optional stretch choices

Choose one if the core lab is complete:

1. Add a push button that changes LED behavior.
2. Rewrite blink logic without `delay()` using `millis()`.
3. Create a three-LED traffic light simulation.

---


# Required Repository Structure

```text
orion-engineering-labs/
└── week_01_electrical_foundations/
    ├── README.md
    ├── code/
    │   └── led_status_controller/
    │       └── led_status_controller.ino
    ├── diagrams/
    │   └── circuit_diagram.png
    ├── docs/
    │   ├── concept_notes.md
    │   ├── engineering_mindset_notes.md
    │   ├── ohms_law_resistor_calculation.md
    │   ├── component_notes.md
    │   ├── troubleshooting_notes.md
    │   └── git_commit_history.md
    ├── evidence/
    │   ├── evidence_index.md
    │   ├── breadboard_photo.jpg
    │   ├── multimeter_measurement_photo.jpg
    │   └── github_repository_screenshot.png
    ├── test_logs/
    │   ├── test_log.md
    │   ├── measurement_table.md
    │   └── timing_observations.md
    └── weekly_report.md
```

---


# Step-by-Step Lab Procedure

## Step 1 — Prepare the repository

Create the folder structure before building. This teaches that engineering documentation is not an afterthought.

## Step 2 — Write the starting README

Include:

- Project name.
- Intern name.
- Week objective.
- Hardware list.
- Software list.
- Planned evidence.

## Step 3 — Study components

Before wiring, identify:

- LED anode.
- LED cathode.
- Resistor value.
- Arduino GND.
- Digital pins.
- Breadboard rows.

## Step 4 — Calculate resistor value

Use:

```text
R = (Vsupply - Vled) / Iled
```

Document your assumptions.

## Step 5 — Build LED 1 circuit

Recommended path:

```text
Arduino pin 8 → resistor → LED anode → LED cathode → GND
```

## Step 6 — Program LED 1

Write a 1000 ms ON / 1000 ms OFF blink program.

## Step 7 — Modify timing

Test:

- 1000/1000 ms.
- 500/500 ms.
- 200/800 ms.

Record observations.

## Step 8 — Add LED 2

Use a separate pin and separate resistor.

Recommended:

```text
Arduino pin 9 → resistor → LED 2 anode → LED 2 cathode → GND
```

## Step 9 — Measure voltages

Measure:

- 5V to GND.
- Pin 8 HIGH to GND.
- Pin 8 LOW to GND.
- LED 1 voltage drop.
- Resistor 1 voltage drop.

Recommended additional measurements after the baseline five are complete:

- Pin 9 HIGH to GND.
- Pin 9 LOW to GND.
- LED 2 voltage drop.
- Resistor 2 voltage drop.

## Step 10 — Create circuit diagram

Diagram must show:

- Arduino pins.
- Resistors.
- LEDs.
- GND.
- Pin numbers.
- Component labels.

## Step 11 — Complete required test cases

Use the test log table later in this lab file.

At minimum, confirm the upload, LED behaviors, measurement checks, wiring consistency, resistor usage, and troubleshooting entry.

## Step 12 — Document troubleshooting

Even if everything worked, create one learning-based troubleshooting entry. Example: intentionally reverse an LED, observe behavior, correct it, and document the lesson.

## Step 13 — Complete required validation artifacts

Before the final push, complete the required validation artifacts in this order:

1. fill in the measurement table
2. fill in the test log
3. confirm the deliverable checklist

The following sections are part of the required lab workflow, not optional reference material.

### Measurement table template

Create `test_logs/measurement_table.md`.

```markdown
# Week 01 Measurement Table

| Measurement | Expected Approximate Value | Actual Value | Notes |
|---|---:|---:|---|
| Arduino 5V to GND | ~5.0V | | |
| Pin 8 HIGH to GND | ~5.0V | | |
| Pin 8 LOW to GND | ~0.0V | | |
| Pin 9 HIGH to GND | ~5.0V | | |
| Pin 9 LOW to GND | ~0.0V | | |
| LED 1 voltage drop | Depends on color | | |
| LED 1 resistor voltage drop | Remaining voltage | | |
| LED 2 voltage drop | Depends on color | | |
| LED 2 resistor voltage drop | Remaining voltage | | |
```

### Test case template

Create `test_logs/test_log.md`.

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence |
|---|---|---|---|---|---|
| TC-01 | Code uploads successfully | Upload completes without error | | | |
| TC-02 | LED 1 blinks at 1 second interval | LED 1 turns ON/OFF every 1 second | | | |
| TC-03 | LED 1 timing changes correctly | Timing changes are visible | | | |
| TC-04 | LED 2 follows assigned behavior | LED 2 blinks differently than LED 1 | | | |
| TC-05 | Output pin HIGH voltage measured | Pin reads near 5V | | | |
| TC-06 | Output pin LOW voltage measured | Pin reads near 0V | | | |
| TC-07 | Circuit diagram matches breadboard wiring | Diagram and photo align | | | |
| TC-08 | Each LED has its own resistor | Each LED has current limiting | | | |
| TC-09 | Troubleshooting item documented | Troubleshooting log is complete | | | |

### Deliverable checklist

Week 01 is complete only when the repository includes:

1. `README.md`.
2. Arduino source code.
3. Circuit diagram.
4. Breadboard photo.
5. Multimeter measurement table.
6. Multimeter evidence photo.
7. Test log.
8. Troubleshooting notes.
9. Concept notes.
10. Engineering mindset notes.
11. Ohm's Law resistor calculation.
12. Component notes.
13. Evidence index.
14. Git commit history.
15. Weekly report.
16. Optional demo video.

## Step 14 — Commit and push

Minimum commits:

1. Create Week 01 structure.
2. Add concept notes and resistor calculation.
3. Add LED controller code.
4. Add evidence and measurements.
5. Add test log and weekly report.

---


## Lab Submission Rule

The lab is not complete until the intern has code, circuit evidence, measurement evidence, a test log, troubleshooting notes, and a weekly report. A working LED without documentation is not internship-ready work.
