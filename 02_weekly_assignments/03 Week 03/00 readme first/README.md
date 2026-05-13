# Week 03 — Microcontrollers, Interfaces & Modular Embedded Control

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 03  
**Theme:** Microcontroller interfaces, hardware bring-up, startup diagnostics, and modular embedded control  
**Main Lab:** Multi-Interface Embedded Controller  
**Audience:** Engineering interns preparing for embedded systems, robotics, controls, automation, mechatronics, or related technical internships  
**Delivery Standard:** Mentor-guided, beginner-friendly, evidence-driven, technically explainable, and internship-ready

---

## 1. Week Mission

This week teaches the intern how to move from simple input and output work into real device interfaces.

The intern will build a Multi-Interface Embedded Controller that connects to one interface module, verifies the device at startup, prints structured diagnostics, reads device data or status, controls an output based on system state, documents pin and interface mapping, and records at least one failure-mode test.

The visible result is practical: a board communicates with a real interface device and reports meaningful status.

The professional result is deeper: the intern learns how to plan pin usage, check voltage assumptions, bring up hardware safely, validate device detection, organize code into reusable functions, and explain interface behavior clearly.

By the end of the week, the intern should be able to say:

> "I built a multi-interface embedded controller that initialized a hardware module, verified device connection, printed startup diagnostics, read device data or status, controlled an output based on system state, documented the pin map and interface table, and explained the full bring-up and troubleshooting process clearly."

---

## 2. Why This Week Matters Professionally

Embedded interns are often asked to do more than blink LEDs or print single values.

They are expected to bring up hardware modules, confirm interfaces, check pin assumptions, install and validate libraries, and explain why a device did or did not initialize correctly.

This week builds habits that support later work in:

- embedded firmware bring-up
- sensor and display integration
- controls and automation
- test engineering
- robotics prototyping
- hardware-software debugging

---

## 3. Required Week Structure

The Week 03 work package is organized as a modular Markdown delivery.

```text
03 Week 03/
├── 00 readme first/
│   ├── PACKAGE_MANIFEST.md
│   ├── README.md
│   ├── week_03_learning_path.md
│   └── week_03_assignment.md
├── 01 sessions/
│   ├── 01_microcontroller_interfaces_gpio_uart_i2c_spi.md
│   ├── 02_hardware_bring_up_voltage_compatibility_and_board_assumptions.md
│   ├── 03_pin_maps_and_interface_tables.md
│   ├── 04_i2c_wiring_sda_scl_addresses_and_device_detection.md
│   ├── 05_libraries_startup_diagnostics_and_labeled_status.md
│   ├── 06_modular_embedded_control_and_status_outputs.md
│   └── 07_troubleshooting_libraries_addresses_and_interface_failures.md
├── 02 labs/
│   └── lab_01_multi_interface_embedded_controller.md
├── 03 templates/
│   ├── board_assumptions_template.md
│   ├── evidence_index_template.md
│   ├── function_design_notes_template.md
│   ├── git_command_log_template.md
│   ├── git_commit_history_template.md
│   ├── interface_table_template.md
│   ├── library_setup_notes_template.md
│   ├── pin_map_template.md
│   ├── serial_diagnostics_capture_template.md
│   ├── test_log_template.md
│   ├── troubleshooting_log_template.md
│   └── weekly_report_template.md
├── 04 rubrics/
│   └── week_03_rubric.md
└── 05 references/
    └── week_03_references.md
```

This README is the navigation map. The sessions teach the concepts. The lab defines the build. The templates make the documentation repeatable. The rubric defines the quality bar.

---

## 4. Required Sessions

Complete the sessions in order.

| Session | Title | Primary Outcome |
|---:|---|---|
| 01 | Microcontroller Interfaces: GPIO, UART, I2C, and SPI | Understand the core interface families and where they are used. |
| 02 | Hardware Bring-Up, Voltage Compatibility, and Board Assumptions | Verify power and pin assumptions before the module is energized. |
| 03 | Pin Maps and Interface Tables | Document how signals and devices connect before coding grows. |
| 04 | I2C Wiring, SDA, SCL, Addresses, and Device Detection | Wire and verify an interface device using address-aware reasoning. |
| 05 | Libraries, Startup Diagnostics, and Labeled Status | Build startup messages and readable device-state reporting. |
| 06 | Modular Embedded Control and Status Outputs | Organize the project into reusable functions and state-based outputs. |
| 07 | Troubleshooting Libraries, Addresses, and Interface Failures | Diagnose connection and configuration failures with engineering evidence. |

---

## 5. Required Lab

The required lab is:

```text
02 labs/lab_01_multi_interface_embedded_controller.md
```

The intern must build a Multi-Interface Embedded Controller that satisfies the following:

1. Initializes one interface module.
2. Verifies device connection at startup.
3. Reads data or status from the device.
4. Controls at least one output based on device state or threshold behavior.
5. Prints structured diagnostics.
6. Includes a pin map and interface table.
7. Documents board-specific assumptions.
8. Runs at least one failure-mode test.
9. Uses at least three custom functions.
10. Includes a weekly report.

---

## 6. Required Evidence

Every major claim must be supported by a file, screenshot, or code artifact.

Required evidence files:

```text
README.md
code/multi_interface_embedded_controller/multi_interface_embedded_controller.ino
diagrams/wiring_diagram.png
evidence/evidence_index.md
evidence/setup_photo.jpg
evidence/serial_diagnostics_capture.md
docs/board_assumptions.md
docs/pin_map.md
docs/interface_table.md
docs/library_setup_notes.md
docs/function_design_notes.md
docs/debugging_notes.md
docs/git_commit_history.md
test_logs/test_log.md
weekly_report.md
```

Recommended supporting evidence:

```text
short video of startup diagnostics and status LED behavior
optional docs/git_command_log.md when Git is still new or setup problems appear
additional diagnostics capture from a failure-mode test
```

Use the evidence index table format from the templates folder.

---

## 7. Required Repository Structure for Intern Work

The intern should create this working structure:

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

## 8. Recommended Sequence

1. Read this README.
2. Follow `week_03_learning_path.md`.
3. Complete each session in order.
4. Create the repository structure before wiring the module.
5. If Git is still new, use the Git command log template while setting up the repository.
6. Complete the lab.
7. Capture startup diagnostics while the system is running.
8. Record the failure-mode test and troubleshooting notes.
9. Update the evidence index.
10. Complete the weekly report.
11. Perform mentor or self-review using the rubric.
12. Prepare the interview explanation.

---

## 9. Estimated Time Commitment

Recommended time for Week 03:

| Phase | Estimated Time |
|---|---:|
| Orientation and interface planning | 1–2 hours |
| Core interface and bring-up sessions | 4–6 hours |
| Wiring, library setup, and code implementation | 4–7 hours |
| Testing, failure-mode validation, and troubleshooting | 2–4 hours |
| Evidence capture and reporting | 2–4 hours |
| Review and reflection | 1–2 hours |

Total recommended time: **14–25 hours**.

Interns who are new to I2C modules, board pin differences, or library troubleshooting may need the upper end of that range.

---

## 10. Completion Criteria

Week 03 is complete only when:

1. The Multi-Interface Embedded Controller works or the failure is honestly documented.
2. The interface module is initialized and checked at startup.
3. The code prints readable diagnostics.
4. The project includes a pin map and interface table.
5. Board-specific pin or voltage assumptions are documented.
6. The code uses at least three meaningful custom functions.
7. At least one failure-mode test is documented.
8. Test cases are completed or exceptions are explained.
9. The weekly report is complete.
10. The intern can explain the project without reading directly from notes.

---

## 11. Closing Direction

This week is where the program moves into real embedded interface work.

The board is no longer only reading a simple input.

It is now expected to initialize, communicate with, and interpret the status of another device.

That shift matters because it mirrors the kind of bring-up and debugging work that interns encounter in real embedded projects.