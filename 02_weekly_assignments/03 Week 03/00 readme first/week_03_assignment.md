# Week 03 Assignment — Microcontrollers, Interfaces & Modular Embedded Control

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 03  
**Assignment:** Build, validate, document, and explain a Multi-Interface Embedded Controller  
**Main Lab:** Multi-Interface Embedded Controller  
**Required Output:** A complete, reviewable GitHub repository with source code, interface mapping, startup diagnostics, troubleshooting notes, test logs, and a weekly report

---

## 1. Assignment Purpose

This assignment teaches the intern how to handle real interface-based embedded work using professional engineering habits.

The goal is not only to connect a module and make example code run.

The goal is to practice a complete workflow:

```text
Choose → Map → Bring Up → Detect → Read → Control → Test → Troubleshoot → Document → Explain
```

A module that appears to work once is a starting point.

A module that is mapped, brought up safely, checked at startup, integrated into readable code, tested under failure conditions, and documented with evidence is internship-ready engineering practice.

---

## 2. Career-Relevance Purpose

In a real internship, an engineer may ask:

- Which interface are you using and why?
- What pins or signals are involved?
- How did you know the device was actually detected?
- What library or initialization path did you use?
- What happens if the address or wiring is wrong?
- What evidence proves the system behavior?

This assignment gives the intern practice answering those questions with code, signal maps, diagnostics, tests, troubleshooting notes, and explanation instead of generic statements.

---

## 3. Learning Objectives

By completing this assignment, the intern will be able to:

1. Explain GPIO, UART, I2C, and SPI at a beginner engineering level.
2. Wire and test an interface module.
3. Create a pin map.
4. Create an interface table.
5. Initialize a device and verify connection.
6. Print startup diagnostics.
7. Use at least three custom functions.
8. Troubleshoot library, address, or wiring issues.
9. Control an output based on state or threshold behavior.
10. Explain the full bring-up process clearly.

---

## 4. Required Materials and Tools

| Material or Tool | Required? | Purpose |
|---|---:|---|
| Arduino or ESP32 | Yes | Runs the embedded controller. |
| USB cable | Yes | Powers and programs the board. |
| Breadboard | Yes | Supports quick interface wiring. |
| Jumper wires | Yes | Connects the board, interface module, LED, and optional button. |
| LED and resistor | Yes | Provides a visible status output. |
| Push button | Optional | Supports control or test scenarios if useful. |
| I2C module such as MPU6050, OLED, BME280, or I2C LCD | Yes | Provides the real interface device for the lab. |
| Required libraries | Yes | Support device initialization and reading. |
| Arduino IDE or PlatformIO | Yes | Uploads and runs the firmware. |
| VS Code | Recommended | Edits code and documentation. |
| Git | Yes | Tracks engineering progress. |
| GitHub | Yes | Hosts the reviewable project package. |
| Multimeter | Optional | Helps confirm power and wiring assumptions. |

---

## 5. Required Concepts

The intern must complete or review these sessions before final submission:

1. Microcontroller interfaces: GPIO, UART, I2C, and SPI.
2. Hardware bring-up, voltage compatibility, and board assumptions.
3. Pin maps and interface tables.
4. I2C wiring, SDA, SCL, addresses, and device detection.
5. Libraries, startup diagnostics, and labeled status.
6. Modular embedded control and status outputs.
7. Troubleshooting libraries, addresses, and interface failures.

The assignment should point to those session files for concept learning instead of repeating all deep instruction here.

---

## 6. Main Project: Multi-Interface Embedded Controller

Build a microcontroller-based Multi-Interface Embedded Controller.

The system must initialize one interface module, confirm that the device is present, report its startup status through diagnostics, read data or device status, and control at least one output based on the resulting state.

### Functional requirements

| Requirement ID | Requirement |
|---|---|
| R-01 | The system must initialize one interface module. |
| R-02 | The system must verify device connection at startup. |
| R-03 | The system must read data or status from the device. |
| R-04 | The system must control at least one output based on state or threshold behavior. |
| R-05 | Serial diagnostics must be readable and labeled. |
| R-06 | The project must include a pin map. |
| R-07 | The project must include an interface table. |
| R-08 | Board-specific pin or voltage assumptions must be documented. |
| R-09 | The source code must use at least three custom functions. |
| R-10 | The repository must contain diagnostics evidence. |
| R-11 | At least one troubleshooting or failure-mode record must be documented. |
| R-12 | The repository must contain a weekly report. |
| R-13 | The Git commit history must show meaningful checkpoints across planning, bring-up, implementation, and validation. |

---

## 7. Required Folder Structure

Create this structure in GitHub:

```text
orion-engineering-labs/
└── week_03_microcontroller_interfaces/
    ├── README.md
    ├── code/
    │   └── multi_interface_embedded_controller/
    │       └── multi_interface_embedded_controller.ino
    ├── diagrams/
    │   └── wiring_diagram.png
    ├── docs/
    │   ├── board_assumptions.md
    │   ├── pin_map.md
    │   ├── interface_table.md
    │   ├── library_setup_notes.md
    │   ├── function_design_notes.md
    │   ├── debugging_notes.md
    │   └── git_commit_history.md
    ├── evidence/
    │   ├── evidence_index.md
    │   ├── setup_photo.jpg
    │   └── serial_diagnostics_capture.md
    ├── test_logs/
    │   └── test_log.md
    └── weekly_report.md
```

Optional Git onboarding support file:

```text
docs/git_command_log.md
```

---

## 8. Required Session Set

Use these session files as the concept foundation for the lab:

| Session | File | Primary use in this assignment |
|---:|---|---|
| 01 | `01_microcontroller_interfaces_gpio_uart_i2c_spi.md` | Understand the interface families and choose the most relevant one. |
| 02 | `02_hardware_bring_up_voltage_compatibility_and_board_assumptions.md` | Verify that the device can be powered and wired safely. |
| 03 | `03_pin_maps_and_interface_tables.md` | Document signal and interface decisions before debugging becomes harder. |
| 04 | `04_i2c_wiring_sda_scl_addresses_and_device_detection.md` | Wire the device and reason about detection. |
| 05 | `05_libraries_startup_diagnostics_and_labeled_status.md` | Install the library and make startup behavior visible. |
| 06 | `06_modular_embedded_control_and_status_outputs.md` | Structure the code into reusable functions and output logic. |
| 07 | `07_troubleshooting_libraries_addresses_and_interface_failures.md` | Document a real interface failure and explain the fix or failure result. |

---

## 9. Step-by-Step Assignment Procedure

## Step 1 — Prepare the repository

Create the folder structure before wiring and coding.

### Why this matters

Professional work is easier to review when the destination for code, evidence, interface docs, tests, and notes is known before execution begins.

### Evidence to save

```text
README.md
docs/git_commit_history.md
evidence/evidence_index.md
```

If Git is still new, use `03 templates/git_command_log_template.md` to create `docs/git_command_log.md` as optional support documentation while setting up and pushing the repository.

---

## Step 2 — Write the starting README and select the interface module

Before deep wiring or coding begins, create the repository `README.md` so the project intent, interface choice, and evidence plan are visible from the start.

Include:

1. project title
2. week objective
3. board used
4. selected module
5. interface type
6. initial pin or signal plan
7. planned evidence files
8. how to run the project
9. completion status

Choose one interface module such as an OLED, BME280, MPU6050, or I2C LCD and explain why it is useful.

If the selected hardware does not use I2C, the intern must still provide equivalent startup detection, interface mapping, and troubleshooting evidence.

### Evidence to save

```text
README.md
docs/library_setup_notes.md
```

---

## Step 3 — Create the pin map and interface table

Document:

1. signal name
2. board pin
3. device side connection
4. purpose
5. interface direction and notes

### Evidence to save

```text
docs/pin_map.md
docs/interface_table.md
```

---

## Step 4 — Check voltage compatibility and board assumptions

Document the board voltage, device voltage requirements, SDA and SCL pin assumptions, and any pull-up expectations.

### Evidence to save

```text
docs/board_assumptions.md
```

---

## Step 5 — Wire the module and capture the setup

Wire the selected module and photograph the physical setup.

### Evidence to save

```text
diagrams/wiring_diagram.png
evidence/setup_photo.jpg
```

---

## Step 6 — Install the library and document the bring-up path

Record the required library name, version or source if useful, and the example or reference code that informed the first test.

### Evidence to save

```text
docs/library_setup_notes.md
```

---

## Step 7 — Build startup diagnostics and verify the device

Create startup messages that show:

1. system start
2. device initialization attempt
3. detected or not detected status
4. ready or error state

### Evidence to save

```text
evidence/serial_diagnostics_capture.md
code/multi_interface_embedded_controller/multi_interface_embedded_controller.ino
```

---

## Step 8 — Read device data or status and print labeled values

Capture at least one meaningful device value or module state and print it clearly.

### Evidence to save

```text
evidence/serial_diagnostics_capture.md
code/multi_interface_embedded_controller/multi_interface_embedded_controller.ino
```

---

## Step 9 — Control an output based on status or threshold behavior

Use an LED or another simple output to indicate detected state, error state, or threshold logic.

### Evidence to save

```text
evidence/serial_diagnostics_capture.md
code/multi_interface_embedded_controller/multi_interface_embedded_controller.ino
```

---

## Step 10 — Modularize the code into at least three functions

Examples:

- `initializeSystem()`
- `detectDevice()`
- `readDeviceData()`
- `updateStatusLed()`
- `printDiagnostics()`

### Evidence to save

```text
docs/function_design_notes.md
code/multi_interface_embedded_controller/multi_interface_embedded_controller.ino
```

---

## Step 11 — Run and document a failure-mode test

Examples:

- wrong address assumption
- wrong SDA or SCL pins
- missing library
- temporary disconnect
- incorrect power assumption

### Evidence to save

```text
docs/debugging_notes.md
evidence/serial_diagnostics_capture.md
```

---

## Step 12 — Run required test cases

Use the test log template and capture results honestly.

### Evidence to save

```text
test_logs/test_log.md
```

---

## Step 13 — Complete the weekly report

Explain not only what the system did, but how the bring-up process, interface mapping, and diagnostics supported the engineering result.

### Evidence to save

```text
weekly_report.md
```

---

## 10. Required Test Cases

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Startup diagnostics appear | System prints readable startup messages |  |  |  |  |
| TC-02 | Device initializes successfully | Device reports detected or ready status |  |  |  |  |
| TC-03 | Data or module status appears | At least one meaningful value or state is printed |  |  |  |  |
| TC-04 | Output LED responds to state | LED or status output follows the programmed logic |  |  |  |  |
| TC-05 | Serial diagnostics are readable and labeled | Output is understandable without guessing |  |  |  |  |
| TC-06 | Pin map matches the real wiring | Documentation and setup match |  |  |  |  |
| TC-07 | Failure-mode test produces documented behavior | The failure behavior is captured honestly and interpreted |  |  |  |  |

Minimum requirement: complete all practical tests that apply to the selected hardware. If a test cannot be completed, document why and what would be needed to complete it.

---

## 11. Required Validation

Before the week is considered complete, confirm all of the following:

1. the module wiring matches the pin map
2. the device check is visible at startup
3. the diagnostics are labeled and readable
4. the code uses at least three custom functions
5. the status output behavior is understandable
6. one failure-mode test is documented
7. each major requirement has a matching proof item
8. the Git commit history shows meaningful progress from planning through validation
9. the repository README identifies the module, interface, signal plan, and evidence path clearly

---

## 12. Required Evidence

Required proof files:

1. `README.md`
2. `code/multi_interface_embedded_controller/multi_interface_embedded_controller.ino`
3. `diagrams/wiring_diagram.png`
4. `evidence/setup_photo.jpg`
5. `evidence/serial_diagnostics_capture.md`
6. `docs/board_assumptions.md`
7. `docs/pin_map.md`
8. `docs/interface_table.md`
9. `docs/library_setup_notes.md`
10. `docs/function_design_notes.md`
11. `docs/debugging_notes.md`
12. `docs/git_commit_history.md`
13. `test_logs/test_log.md`
14. `evidence/evidence_index.md`
15. `weekly_report.md`

---

## 13. Required Deliverables

1. Week 03 README.
2. Source code.
3. Wiring diagram.
4. Setup photo.
5. Board assumptions notes.
6. Pin map.
7. Interface table.
8. Library setup notes.
9. Serial diagnostics evidence.
10. Function design notes.
11. Troubleshooting notes.
12. Test log.
13. Evidence index.
14. Git commit history.
15. Weekly report.

---

## 14. Weekly Report Requirements

Create `weekly_report.md` with these sections:

1. Summary.
2. Technical concepts practiced.
3. Requirements.
4. Design description.
5. Interface and pin assumptions.
6. Startup diagnostics and device verification.
7. Code structure and functions.
8. Build evidence.
9. Test results.
10. Troubleshooting.
11. Lessons learned.
12. Career connection.
13. Next week preparation.

---

## 15. Mentor Review Questions

1. What interface did you use and why?
2. What are SDA and SCL?
3. How did your code check the device?
4. What happens if the address is wrong?
5. How did the LED indicate status?
6. What was hardest to debug?
7. How does this relate to embedded internships?

---

## 16. Intern Reflection Prompt

Write 150–250 words answering:

> This week I became a stronger engineering intern because...

The response must include specific technical details from the project. Avoid generic statements like "I learned a lot" or "it was interesting."

---

## 17. Stretch Challenges

Complete one stretch challenge if the core assignment is complete:

### Option 1

Run or write an I2C scanner.

### Option 2

Display readings on an OLED or LCD.

### Option 3

Add a clear error state if the device is not detected.

---

## 18. Interview Talking Point

> During Week 03, I built a multi-interface embedded controller that communicated with a module, printed startup diagnostics, read device data, controlled a status output, and documented pin and interface mapping for review.

---

## 19. Completion Criteria

Week 03 is complete only when:

- the main project works or the failure is honestly and clearly documented
- required evidence is saved in the repository
- test cases are completed or exceptions are explained
- troubleshooting notes are included
- the weekly report is complete
- the mentor review has been performed or simulated with honest self-review
- the intern can explain the work without reading directly from notes

---

## 20. Definition of Done

Week 03 is done when a reviewer can open the repository and understand:

1. what interface was used
2. how the device was wired and mapped
3. how the system checked the device at startup
4. what code or technical work was created
5. what tests were performed
6. what worked
7. what did not work or was improved
8. what the intern learned
9. how the work connects to embedded engineering career development