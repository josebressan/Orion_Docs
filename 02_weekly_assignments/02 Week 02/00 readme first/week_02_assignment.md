# Week 02 Assignment — Programming for Engineers & Serial Sensor Console

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 02  
**Assignment:** Build, validate, document, and explain a Serial Sensor Console  
**Main Lab:** Serial Sensor Console  
**Required Output:** A complete, reviewable GitHub repository with source code, wiring evidence, serial evidence, function notes, test logs, debugging notes, and a weekly report

---

## 1. Assignment Purpose

This assignment teaches the intern how to use programming as a practical engineering tool.

The goal is not only to print numbers in the Serial Monitor.

The goal is to practice a complete workflow:

```text
Plan → Wire → Read Inputs → Organize Code → Interpret Data → Test → Debug → Document → Explain
```

A program that prints raw values is a starting point.

A program that prints labeled values, estimates voltage, classifies states, uses functions, captures evidence, and documents debugging is professional engineering practice.

---

## 2. Career-Relevance Purpose

In a real internship, an engineer may ask:

- What input are you reading?
- What does that number mean physically?
- How do you know the reading is correct?
- Why did you structure the code this way?
- What failed during testing?
- What evidence proves the fix?

This assignment gives the intern practice answering those questions with code, logs, screenshots, tests, and explanation instead of generic statements.

---

## 3. Learning Objectives

By completing this assignment, the intern will be able to:

1. Explain serial communication and baud rate.
2. Read analog input from a potentiometer or similar source.
3. Read digital input from a button.
4. Print labeled diagnostic messages.
5. Estimate voltage from ADC readings using board-specific assumptions.
6. Classify analog values into LOW, NORMAL, and HIGH.
7. Use at least two custom functions.
8. Document a debugging process.
9. Capture serial evidence for review.
10. Explain the project clearly in professional language.

---

## 4. Required Materials and Tools

| Material or Tool | Required? | Purpose |
|---|---:|---|
| Microcontroller board | Yes | Runs the Serial Sensor Console. |
| USB cable | Yes | Powers and programs the board. |
| Breadboard | Yes | Supports quick input wiring. |
| Jumper wires | Yes | Connects the board, potentiometer, button, and optional LED. |
| 10k potentiometer or equivalent analog source | Yes | Provides a changing analog signal. |
| Push button | Yes | Provides a digital input state. |
| 220 ohm or 330 ohm resistor for optional LED | Optional | Supports stretch indication output. |
| Arduino IDE or PlatformIO | Yes | Uploads and runs the firmware. |
| VS Code | Recommended | Edits code and documentation. |
| Git | Yes | Tracks engineering progress. |
| GitHub | Yes | Hosts the reviewable project package. |
| Spreadsheet software or plain Markdown table | Optional | Helps review serial logs if CSV-style output is used. |

---

## 5. Required Concepts

The intern must complete or review these sessions before final submission:

1. Programming as engineering workflow.
2. Serial communication and baud rate.
3. Analog input and ADC.
4. Digital input and button logic.
5. Structured code and functions.
6. Labeled output, voltage estimation, and state classification.
7. Debugging with engineering evidence.

The assignment should point to those session files for concept learning instead of repeating all of the deep instruction here.

---

## 6. Main Project: Serial Sensor Console

Build a microcontroller-based Serial Sensor Console.

The system must read one analog input and one digital input, interpret the readings, and print structured serial output that a mentor can follow.

### Functional requirements

| Requirement ID | Requirement |
|---|---|
| R-01 | The system must read one analog input. |
| R-02 | The system must read one digital input. |
| R-03 | The system must start serial communication at a documented baud rate. |
| R-04 | Serial output must label the analog reading clearly. |
| R-05 | Serial output must label the button state clearly. |
| R-06 | The program must estimate voltage or explain the chosen interpretation method clearly. |
| R-07 | The analog reading must be classified into LOW, NORMAL, or HIGH. |
| R-08 | The source code must use at least two custom functions. |
| R-09 | The repository must contain serial evidence. |
| R-10 | At least one troubleshooting record must be documented. |
| R-11 | The repository must contain a weekly report. |
| R-12 | The Git commit history must show at least three meaningful commits. |

---

## 7. Required Folder Structure

Create this structure in GitHub:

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
    │   ├── git_command_log.md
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

## 8. Required Session Set

Use these session files as the concept foundation for the lab:

| Session | File | Primary use in this assignment |
|---:|---|---|
| 01 | `01_programming_as_engineering_workflow.md` | Understand why the code should be structured and documented. |
| 02 | `02_serial_communication_and_baud_rate.md` | Start and verify serial output. |
| 03 | `03_analog_input_and_adc.md` | Read and interpret analog values. |
| 04 | `04_digital_input_and_button_logic.md` | Wire and read the button correctly. |
| 05 | `05_structured_code_and_functions.md` | Create reusable functions. |
| 06 | `06_labeled_output_voltage_estimation_and_state_classification.md` | Turn raw values into meaningful output. |
| 07 | `07_debugging_with_engineering_evidence.md` | Document and explain a real debugging case. |

---

## 9. Step-by-Step Assignment Procedure

## Step 1 — Prepare the repository

Create the folder structure before writing the final program.

### Why this matters

Professional work is easier to review when the destination for code, evidence, tests, and notes is known before execution begins.

### Evidence to save

```text
README.md
docs/git_commit_history.md
evidence/evidence_index.md
```

If Git is still new, use `03 templates/git_command_log_template.md` to create `docs/git_command_log.md` as optional support documentation while setting up and pushing the repository.

---

## Step 2 — Write the starting README

Include:

1. project title
2. week objective
3. hardware list
4. software list
5. pin assignment table
6. evidence plan
7. how to run the project
8. completion status

### Evidence to save

```text
README.md
```

---

## Step 3 — Wire the analog input

Use a potentiometer or equivalent analog source.

Recommended path:

```text
5V → potentiometer outer pin
GND → potentiometer outer pin
middle pin → analog input pin
```

### Evidence to save

```text
diagrams/wiring_diagram.png
evidence/breadboard_photo.jpg
```

---

## Step 4 — Wire the digital input

Use either external pull-down logic or internal pull-up logic and document the choice.

### Evidence to save

```text
README.md
diagrams/wiring_diagram.png
```

---

## Step 5 — Start serial communication and confirm readable output

Initialize serial communication and verify that the Serial Monitor is using the correct baud rate.

### Evidence to save

```text
evidence/serial_monitor_screenshot.png
evidence/serial_monitor_output_capture.md
```

---

## Step 6 — Read the analog and digital inputs

Capture the raw values in code and confirm they change when the potentiometer turns or the button state changes.

### Evidence to save

```text
code/serial_sensor_console/serial_sensor_console.ino
evidence/serial_monitor_output_capture.md
```

---

## Step 7 — Create at least two custom functions

Examples:

- `readAnalogVoltage()`
- `classifyAnalogValue()`
- `readButtonState()`
- `printStatusLine()`

### Evidence to save

```text
docs/function_design_notes.md
code/serial_sensor_console/serial_sensor_console.ino
```

---

## Step 8 — Estimate voltage and classify state

Use the board-specific ADC range assumption and document it clearly.

The serial output should show:

- raw analog value
- estimated voltage
- LOW, NORMAL, or HIGH zone
- button state

### Evidence to save

```text
docs/adc_voltage_notes.md
evidence/serial_monitor_output_capture.md
```

---

## Step 9 — Create and fix one debugging case

Examples:

- wrong baud rate
- wrong input pin
- inverted button logic
- unstable threshold logic

### Evidence to save

```text
docs/debugging_notes.md
evidence/serial_monitor_output_capture.md
```

---

## Step 10 — Run required test cases

Use the test log template and capture results honestly.

### Evidence to save

```text
test_logs/test_log.md
```

---

## Step 11 — Complete the weekly report

Explain not only what the program did, but why the structure and evidence matter professionally.

### Evidence to save

```text
weekly_report.md
```

---

## 10. Required Test Cases

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Serial Monitor connects at the correct baud rate | Output is readable and stable |  |  |  |  |
| TC-02 | Potentiometer low range shows LOW | LOW classification appears at low input range |  |  |  |  |
| TC-03 | Potentiometer middle range shows NORMAL | NORMAL classification appears at middle range |  |  |  |  |
| TC-04 | Potentiometer high range shows HIGH | HIGH classification appears at high range |  |  |  |  |
| TC-05 | Button not pressed shows the correct state | Button state is reported correctly |  |  |  |  |
| TC-06 | Button pressed shows the correct state | Button state changes correctly |  |  |  |  |
| TC-07 | Voltage estimate changes as the potentiometer turns | Reported estimate changes logically with analog input |  |  |  |  |
| TC-08 | The program uses at least two custom functions | Code is organized into reusable functions |  |  |  |  |
| TC-09 | The debugging case is documented clearly | Troubleshooting record shows reasoning and fix |  |  |  |  |

Minimum requirement: complete all practical tests that apply to the selected hardware. If a test cannot be completed, document why and what would be needed to complete it.

---

## 11. Required Validation

Before the week is considered complete, confirm all of the following:

1. the serial output is readable
2. the analog input responds to change
3. the digital input responds to state change
4. the code includes at least two custom functions
5. the zone classification is understandable
6. the debugging record includes a real observation and test
7. each major requirement has a matching proof item

---

## 12. Required Evidence

Required proof files:

1. `README.md`
2. `code/serial_sensor_console/serial_sensor_console.ino`
3. `diagrams/wiring_diagram.png`
4. `evidence/breadboard_photo.jpg`
5. `evidence/serial_monitor_screenshot.png`
6. `evidence/serial_monitor_output_capture.md`
7. `docs/function_design_notes.md`
8. `docs/adc_voltage_notes.md`
9. `docs/debugging_notes.md`
10. `docs/git_commit_history.md`
11. `test_logs/test_log.md`
12. `evidence/evidence_index.md`
13. `weekly_report.md`

---

## 13. Required Deliverables

1. Week 02 README.
2. Source code.
3. Wiring diagram.
4. Breadboard photo.
5. Serial Monitor screenshot or output capture.
6. Test log.
7. Troubleshooting notes.
8. Weekly report.
9. Git commit history.

---

## 14. Weekly Report Requirements

Create `weekly_report.md` with these sections:

1. Summary.
2. Technical concepts practiced.
3. Requirements.
4. Design description.
5. Inputs and interpretation logic.
6. Code structure and functions.
7. Build evidence.
8. Test results.
9. Troubleshooting.
10. Lessons learned.
11. Career connection.
12. Next week preparation.

---

## 15. Mentor Review Questions

1. What is serial communication used for in this project?
2. Why must the baud rate match?
3. What does the ADC reading represent?
4. How did you estimate voltage?
5. Why did you create functions?
6. What bug did you debug?
7. How do serial logs help engineers?

---

## 16. Intern Reflection Prompt

Write 150–250 words answering:

> This week I became a stronger engineering intern because...

The response must include specific technical details from the project. Avoid generic statements like "I learned a lot" or "it was interesting."

---

## 17. Stretch Challenges

Complete one stretch challenge if the core assignment is complete:

### Option 1

Format the serial output as CSV-friendly rows.

### Option 2

Turn on an LED when the analog reading is HIGH.

### Option 3

Allow a serial command to change the reporting speed.

---

## 18. Interview Talking Point

> During Week 02, I built a Serial Sensor Console that reads analog and digital inputs, estimates voltage, classifies sensor states, organizes the logic into functions, and reports structured diagnostic output through serial communication.

---

## 19. Completion Criteria

Week 02 is complete only when:

- the main project works or the failure is honestly and clearly documented
- required evidence is saved in the repository
- test cases are completed or exceptions are explained
- troubleshooting notes are included
- the weekly report is complete
- the mentor review has been performed or simulated with honest self-review
- the intern can explain the work without reading directly from notes

---

## 20. Definition of Done

Week 02 is done when a reviewer can open the repository and understand:

1. what the system reads
2. how the code is structured
3. how the analog value was interpreted
4. what debugging happened
5. what evidence proves the result

If the code runs but those answers are still unclear, the assignment is not done yet.