# Engineering Notebook Template

## Purpose

Use the engineering notebook to capture work while it is happening.

This is the raw technical record.

It should contain enough detail that a mentor can understand what was attempted, what was observed, and what should happen next.

## Expected Detail Level

For a normal ORION session, include:

- 1 clear objective
- 3 to 8 meaningful steps
- at least 1 observation, measurement, or validation point
- any issue or uncertainty that affected the work
- a clear next action

## Notebook Entry Template

## Date

YYYY-MM-DD

## Session objective

Describe what you intended to accomplish in this session.

## Background concept

Explain the technical concept being applied. Keep this brief but specific.

## Components and tools used

| Item | Purpose |
|---|---|
|  |  |

## Circuit or system description

Explain how the system is connected or structured.

## Diagram or photo reference

Add a link to a diagram, photo, or schematic.

## Steps performed

1. 
2. 
3. 

## Measurements or observations

| Test/Observation | Expected result | Actual result | Pass/Fail | Notes |
|---|---:|---:|---|---|
|  |  |  |  |  |

## Problems encountered

Describe any issues, failures, confusing results, or unexpected behavior.

## Troubleshooting actions

Explain what you checked and what changed.

## Final result

Summarize the status at the end of the session.

## Lessons learned

List 3–5 specific lessons.

## Next action

What should happen next?

## Filled Example — Week 1 LED Circuit Session

### Date

2026-06-03

### Session objective

Calculate a safe resistor value and build the first working LED circuit on the breadboard.

### Background concept

This session applies Ohm's Law to current limiting for an LED driven by a microcontroller output.

### Components and tools used

| Item | Purpose |
|---|---|
| Arduino Uno | Output source for LED control |
| Red LED | Visual indicator |
| 330 ohm resistor | Current limiting |
| Breadboard and jumper wires | Prototyping |
| Multimeter | Voltage verification |

### Circuit or system description

Pin 8 drives the LED through a 330-ohm resistor, and the LED returns to ground.

### Diagram or photo reference

`diagrams/week_01_led_path_sketch.png`

### Steps performed

1. Reviewed LED polarity and resistor color code.
2. Calculated an ideal resistor near 300 ohms and selected 330 ohms as a safe common value.
3. Built the LED path on the breadboard and checked the ground return.
4. Uploaded a simple blink sketch.

### Measurements or observations

| Test/Observation | Expected result | Actual result | Pass/Fail | Notes |
|---|---:|---:|---|---|
| Pin 8 HIGH to GND | ~5.0V | 4.96V | Pass | Output behaved as expected |
| LED behavior | Visible blink | Visible blink | Pass | Timing matched 1-second interval |

### Problems encountered

The LED did not turn on during the first attempt.

### Troubleshooting actions

Checked polarity, confirmed resistor placement, and measured the output pin. The LED orientation was reversed and was then corrected.

### Final result

The LED blink circuit worked and the resistor selection was documented.

### Lessons learned

1. A correct code upload does not prove the circuit path is correct.
2. Resistor selection should be documented before wiring.
3. A quick voltage measurement is better than guessing.

### Next action

Add a second LED and compare timing patterns.
