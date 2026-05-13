# Lab 01 — Serial Sensor Console

# Main Lab — Serial Sensor Console

## Lab objective

Build a microcontroller-based Serial Sensor Console that reads one analog input and one digital input, prints structured serial output, and documents the system as reviewable engineering work.

## System requirements

1. Read one analog input.
2. Read one digital input.
3. Start serial communication at a documented baud rate.
4. Print a readable status line.
5. Estimate voltage or document the chosen board-specific interpretation method.
6. Classify the analog input into LOW, NORMAL, or HIGH.
7. Use at least two custom functions.
8. Capture at least 20 lines of serial output or an equivalent readable screenshot set.
9. Document at least one troubleshooting case.
10. Include README, code, diagram, evidence, test log, and weekly report.

## Optional stretch choices

Choose one if the core lab is complete:

1. Format the output as CSV-friendly rows.
2. Drive an LED when the analog zone is HIGH.
3. Accept a serial command that changes the reporting interval.

---

## Required Repository Structure

```text
orion-engineering-labs/
└── week_02_programming_for_engineers/
    ├── README.md
    ├── code/
    │   └── serial_sensor_console/
    │       └── serial_sensor_console.ino
    ├── diagrams/
    │   └── wiring_diagram.png
    ├── docs/
    │   ├── adc_voltage_notes.md
    │   ├── debugging_notes.md
    │   ├── function_design_notes.md
    │   └── git_commit_history.md
    ├── evidence/
    │   ├── evidence_index.md
    │   ├── breadboard_photo.jpg
    │   ├── serial_monitor_output_capture.md
    │   └── serial_monitor_screenshot.png
    ├── test_logs/
    │   └── test_log.md
    └── weekly_report.md
```

---

## Step-by-Step Lab Procedure

## Step 1 — Prepare the repository and evidence files

Create the folder structure before writing the final code.

This reinforces that engineering evidence is planned, not added as an afterthought.

## Step 2 — Write the README and pin assignment table

Include:

- project name
- objective
- board used
- analog pin
- digital pin
- button logic choice
- planned evidence files

## Step 3 — Wire the analog input

Recommended potentiometer wiring:

```text
5V → potentiometer outer pin
GND → potentiometer outer pin
A0 or equivalent analog pin → potentiometer middle pin
```

## Step 4 — Wire the button input

Choose one logic model and document it.

Option A: external pull-down  
Option B: internal pull-up

## Step 5 — Start serial communication

Use a documented baud rate and confirm the output is readable in the Serial Monitor.

## Step 6 — Read the raw inputs

Read the analog value and button state and print both.

At this stage, the output can still be simple.

## Step 7 — Add functions

Create at least two custom functions.

Recommended choices:

- `estimateVoltage()`
- `classifyAnalogValue()`
- `isButtonPressed()`
- `printStatusLine()`

## Step 8 — Add interpretation logic

Add:

- voltage estimation
- LOW, NORMAL, and HIGH classification
- readable button state output

## Step 9 — Capture serial evidence

Save at least 20 lines of output or a combination of screenshots and written capture notes that proves the system changes across different conditions.

## Step 10 — Create the wiring diagram

The diagram must show:

- board pins
- potentiometer connection
- button connection
- any optional LED used in the stretch challenge

## Step 11 — Complete required test cases

Use the test log template later in this file.

At minimum, confirm serial connection, analog range changes, button state changes, classification behavior, and debugging documentation.

## Step 12 — Document troubleshooting

Even if the system works quickly, create one learning-based debugging record.

Examples:

- wrong baud rate
- inverted button logic
- mislabeled analog threshold

## Step 13 — Complete required validation artifacts

Before the final push, complete the required validation artifacts in this order:

1. fill in the serial output capture
2. fill in the test log
3. confirm the deliverable checklist

The following sections are part of the required lab workflow, not optional reference material.

### Serial output capture template

Create `evidence/serial_monitor_output_capture.md`.

```markdown
# Week 02 Serial Monitor Output Capture

## Test Conditions

- Board:
- Baud rate:
- Analog input source:
- Button logic:

## Output Sample

```text
Paste at least 20 lines of output here.
```

## Interpretation Notes

- What changed when the analog input moved?
- What changed when the button state changed?
- Which lines prove LOW, NORMAL, and HIGH behavior?
```

### Test case template

Create `test_logs/test_log.md`.

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Serial Monitor connects at correct baud rate | Output is readable | | | | |
| TC-02 | Analog low range shows LOW | LOW label appears | | | | |
| TC-03 | Analog middle range shows NORMAL | NORMAL label appears | | | | |
| TC-04 | Analog high range shows HIGH | HIGH label appears | | | | |
| TC-05 | Button released shows correct state | RELEASED is reported correctly | | | | |
| TC-06 | Button pressed shows correct state | PRESSED is reported correctly | | | | |
| TC-07 | Voltage estimate changes logically | Estimate changes with analog input | | | | |
| TC-08 | Functions improve structure | At least two custom functions are present | | | | |
| TC-09 | Debugging record is complete | Troubleshooting entry shows reasoning and fix | | | | |

### Deliverable checklist

Week 02 is complete only when the repository includes:

1. `README.md`
2. source code
3. wiring diagram
4. breadboard photo
5. serial output capture or screenshot evidence
6. function design notes
7. ADC or voltage interpretation notes
8. debugging notes
9. test log
10. evidence index
11. Git commit history
12. weekly report

## Step 14 — Commit and push

Minimum commits:

1. create Week 02 structure
2. add wiring and initial serial test
3. add working code with functions
4. add evidence and debugging notes
5. add test log and weekly report

---

## Lab Submission Rule

The lab is not complete until the intern has code, wiring evidence, serial evidence, structured test results, troubleshooting notes, and a weekly report.

Readable output without documentation is not internship-ready work.