# Main Lab — Multi-Interface Embedded Controller

## Lab objective

Build a microcontroller-based interface project that initializes one hardware module, verifies whether the device is present, reads device data or status, and controls a visible output based on the resulting system state.

## System requirements

1. Initialize one interface module.
2. Verify device connection at startup.
3. Read data or status from the device.
4. Control at least one output based on state or threshold behavior.
5. Print readable startup and runtime diagnostics.
6. Create a pin map and interface table.
7. Document board-specific assumptions.
8. Use at least three custom functions.
9. Run at least one failure-mode test.
10. Include README, code, diagrams, evidence, tests, and a weekly report.

## Optional stretch choices

Choose one if the core lab is complete:

1. Run an I2C scanner and record the result.
2. Display readings on an OLED or LCD.
3. Create a distinct error-state output when the device is not detected.

---

## Required Repository Structure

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

## Step-by-Step Lab Procedure

## Step 1 — Prepare the repository and documentation files

Create the folder structure before wiring the module.

This reinforces that interface engineering work is supposed to be reviewable from the beginning.

## Step 2 — Write the README and record the interface plan

Before deep wiring or coding begins, create `README.md` so a reviewer can see the intended module, interface, signal plan, and evidence path.

Include:

- project name
- week objective
- board used
- selected module
- interface type
- initial pin or signal plan
- planned evidence files
- completion status

Choose one interface module and document:

- module name
- interface type
- why it was selected
- what the module should provide to the system

If the selected hardware does not use I2C, the intern must still provide equivalent startup detection, interface mapping, and troubleshooting evidence.

## Step 3 — Check board assumptions and voltage compatibility

Before powering the module, document:

- board type
- board voltage
- expected interface pins
- module voltage requirements
- any important notes about pull-ups, addresses, or default pins

## Step 4 — Create the pin map and interface table

Use the templates from the Week 03 templates folder.

The map and the table must be created before the full code is written.

## Step 5 — Wire the module and photograph the setup

Create a wiring diagram and capture one clear setup photo.

## Step 6 — Install the library and document the setup path

Record the library name and the example or reference that helped start the integration.

## Step 7 — Build startup diagnostics

At minimum, the startup diagnostics should show:

1. system start
2. interface initialization attempt
3. device detected or not detected
4. ready or error state

## Step 8 — Verify device detection

Use the code to confirm whether the module is responding.

Do not move directly to final device logic until the detection path is visible in the diagnostics.

## Step 9 — Read device data or status and print labeled values

Capture at least one meaningful value or state from the module and print it clearly.

## Step 10 — Add the status output behavior

Drive an LED or another simple output based on:

- device detected state
- error state
- threshold condition

## Step 11 — Modularize the code

Use at least three custom functions.

Recommended functions:

- `initializeSystem()`
- `detectDevice()`
- `readDeviceData()`
- `updateStatusLed()`
- `printDiagnostics()`

## Step 12 — Run the failure-mode test

Create one meaningful failure condition such as:

- wrong address
- wrong SDA or SCL assumption
- temporary disconnect
- disabled detection step

Document what happened and how the diagnostics responded.

## Step 13 — Complete the required validation artifacts

Before the final push, complete the required validation artifacts in this order:

1. fill in the diagnostics capture
2. fill in the test log
3. confirm the deliverable checklist

The following sections are part of the required lab workflow, not optional reference material.

### Diagnostics capture template

Create `evidence/serial_diagnostics_capture.md`.

```markdown
# Week 03 Serial Diagnostics Capture

## Test Conditions

- Board:
- Module:
- Interface:
- Expected address or detection method:
- Status output logic:

## Startup and Runtime Output Sample

```text
Paste the startup messages and at least several lines of runtime diagnostics here.
```

## Interpretation Notes

- Which lines prove device detection?
- Which lines prove ready or error state?
- Which lines show the output status logic?
- Which lines capture the failure-mode test?
```

### Test case template

Create `test_logs/test_log.md`.

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Startup messages appear | The startup sequence is readable | | | | |
| TC-02 | Device initializes successfully | Device is detected or reports ready | | | | |
| TC-03 | Data or module status appears | At least one meaningful value or state is printed | | | | |
| TC-04 | Output LED responds to state | LED follows the programmed state logic | | | | |
| TC-05 | Diagnostics are readable and labeled | Output can be interpreted without guessing | | | | |
| TC-06 | Pin map matches the real wiring | Documentation and setup match | | | | |
| TC-07 | Failure-mode test produces documented behavior | The failure behavior is visible and explained | | | | |

### Deliverable checklist

Week 03 is complete only when the repository includes:

1. `README.md`
2. source code
3. wiring diagram
4. setup photo
5. board assumptions notes
6. pin map
7. interface table
8. library setup notes
9. diagnostics capture
10. function design notes
11. debugging notes
12. test log
13. evidence index
14. Git commit history
15. weekly report

## Step 14 — Commit and push

Minimum commits:

1. create Week 03 structure and documentation plan
2. add interface mapping and bring-up notes
3. add initial detection code and diagnostics
4. add modular logic and status output
5. add tests, troubleshooting, and the weekly report

---

## Lab Submission Rule

The lab is not complete until the intern has code, interface documentation, diagnostics evidence, a failure-mode test, a test log, troubleshooting notes, and a weekly report.

A connected module without bring-up evidence is not internship-ready work.