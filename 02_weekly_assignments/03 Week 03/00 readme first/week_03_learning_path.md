# Week 03 Learning Path — Microcontrollers, Interfaces & Modular Embedded Control

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 03  
**Main Lab:** Multi-Interface Embedded Controller  
**Purpose:** Guide the intern through interface selection, bring-up, validation, modular implementation, troubleshooting, and explanation.

---

## 1. How to Use This Learning Path

This learning path is the recommended workflow for completing Week 03.

The intern should not start by wiring a module and hoping the example code works.

The intern should first understand the interface, verify power and pin assumptions, map the signals, check startup behavior, validate device detection, structure the code, and then document the result clearly.

Every major concept should follow this cycle:

```text
Understand → Plan → Map → Bring Up → Validate → Troubleshoot → Document → Explain
```

The goal is not only to connect a device.

The goal is to build professional bring-up discipline.

---

## 2. Weekly Learning Outcomes

By the end of Week 03, the intern should be able to:

1. Explain the role of GPIO, UART, I2C, and SPI at a beginner engineering level.
2. Select a hardware interface module and justify the choice.
3. Create a pin map and interface table before deep implementation begins.
4. Verify voltage and board-specific pin assumptions.
5. Initialize a device and confirm connection at startup.
6. Print startup diagnostics and labeled device status.
7. Use at least three custom functions.
8. Control an output based on device status or threshold logic.
9. Document at least one interface failure-mode test.
10. Explain the full build, detection, and debugging process clearly.

---

## 3. Phase-Based Weekly Flow

## Phase 1 — Orientation and Interface Framing

**Recommended time:** 1–2 hours  
**Primary files:** `README.md`, `sessions/01_microcontroller_interfaces_gpio_uart_i2c_spi.md`

### Goals

- Understand the Week 03 mission.
- Understand the difference between the main interface families.
- Decide which interface module will be used for the lab.

### Required actions

1. Read `README.md`.
2. Read `sessions/01_microcontroller_interfaces_gpio_uart_i2c_spi.md`.
3. Choose one module for the week.
4. Document why that module is useful.
5. Make the first planning commit once the repository structure exists.

### Evidence to save

```text
README.md
docs/git_commit_history.md
evidence/evidence_index.md
```

### Pause and verify

Before moving forward, the intern should be able to explain:

- What interface will this project use?
- Why is that interface useful in embedded work?
- What does the module add to the project that Week 02 did not include?

---

## Phase 2 — Bring-Up Planning and Signal Mapping

**Recommended time:** 2–3 hours  
**Primary files:** `sessions/02_hardware_bring_up_voltage_compatibility_and_board_assumptions.md`, `sessions/03_pin_maps_and_interface_tables.md`

### Goals

- Verify safe power assumptions.
- Document the signals before wiring.

### Required actions

1. Check the module voltage requirements.
2. Record board-specific pin assumptions.
3. Create `docs/pin_map.md`.
4. Create `docs/interface_table.md`.
5. Create `docs/board_assumptions.md`.

### Evidence to save

```text
docs/board_assumptions.md
docs/pin_map.md
docs/interface_table.md
```

### Pause and verify

The intern should be able to answer:

- Which pins carry power, ground, SDA, SCL, or other signals?
- What voltage assumptions are being made?
- What risk would exist if those assumptions were wrong?

---

## Phase 3 — Wiring, Libraries, and Device Detection

**Recommended time:** 3–5 hours  
**Primary files:** `sessions/04_i2c_wiring_sda_scl_addresses_and_device_detection.md`, `sessions/05_libraries_startup_diagnostics_and_labeled_status.md`

### Goals

- Wire the module correctly.
- Install the required library.
- Verify that the device is detected and ready.

### Required actions

1. Wire the selected module.
2. Photograph the setup.
3. Install the required library.
4. Document the library name and example or reference used.
5. Build startup diagnostics that show device initialization and ready or error state.

### Evidence to save

```text
evidence/setup_photo.jpg
docs/library_setup_notes.md
evidence/serial_diagnostics_capture.md
```

### Pause and verify

The intern should be able to answer:

- What address or detection method is being used?
- What does the startup output prove?
- How would you know the device was not detected correctly?

---

## Phase 4 — Modular Build and Status Output Logic

**Recommended time:** 3–5 hours  
**Primary files:** `sessions/06_modular_embedded_control_and_status_outputs.md`, `02 labs/lab_01_multi_interface_embedded_controller.md`

### Goals

- Read device data or status.
- Control an output from the interpreted state.
- Structure the code into reusable functions.

### Required actions

1. Read device data or module status.
2. Print labeled diagnostics.
3. Control an LED or other output based on state or threshold.
4. Use at least three custom functions.
5. Create function design notes.

### Evidence to save

```text
code/multi_interface_embedded_controller/multi_interface_embedded_controller.ino
docs/function_design_notes.md
evidence/serial_diagnostics_capture.md
```

### Pause and verify

The intern should be able to explain:

- Which function initializes the system?
- Which function reads the module?
- Which function controls the output or prints diagnostics?

---

## Phase 5 — Failure Testing and Validation

**Recommended time:** 2–4 hours  
**Primary files:** `sessions/07_troubleshooting_libraries_addresses_and_interface_failures.md`, `03 templates/test_log_template.md`, `03 templates/troubleshooting_log_template.md`

### Goals

- Test normal behavior.
- Test one meaningful failure mode.
- Document the reasoning behind the fix or interpretation.

### Required actions

1. Run all required test cases.
2. Create one failure-mode test such as a wrong address, temporary disconnect, wrong pin assumption, or missing initialization condition.
3. Record the troubleshooting chain using problem, observation, hypothesis, test, result, fix, and lesson learned.
4. Confirm the diagnostics or output show the expected failure behavior.

### Evidence to save

```text
test_logs/test_log.md
docs/debugging_notes.md
evidence/serial_diagnostics_capture.md
```

### Pause and verify

The intern should be able to answer:

- What failed?
- What observation changed the debugging direction?
- What evidence proves the detection logic or fix worked?

---

## Phase 6 — Evidence and Documentation

**Recommended time:** 2–3 hours  
**Primary files:** `03 templates/evidence_index_template.md`, `03 templates/weekly_report_template.md`

### Goals

- Organize proof so another person can review the interface work.
- Convert the work into a professional weekly report.

### Required actions

1. Update the evidence index.
2. Confirm each major requirement has a matching proof item.
3. Complete the weekly report with technical detail.
4. Update the Git commit history notes.

### Evidence to save

```text
evidence/evidence_index.md
weekly_report.md
docs/git_commit_history.md
```

### Pause and verify

The intern should be able to answer:

- Which file proves the device was detected?
- Which file proves the interface mapping was documented?
- Which file proves the failure-mode test was actually run?

---

## Phase 7 — Mentor Review and Reflection

**Recommended time:** 1–2 hours  
**Primary files:** `04 rubrics/week_03_rubric.md`, `week_03_assignment.md`

### Goals

- Evaluate the work honestly.
- Practice technical explanation.
- Close the week with reflection and readiness for the next stage.

### Required actions

1. Review the work using the rubric.
2. Answer the mentor review questions from `week_03_assignment.md`.
3. Complete the reflection prompt.
4. Write the next-week preparation section in the weekly report.

### Evidence to save

```text
weekly_report.md
docs/debugging_notes.md
docs/git_commit_history.md
```

### Final readiness checkpoint

Before the week is considered complete, the intern should be able to:

1. explain which interface was used and why
2. show the pin map and interface table
3. explain how the code checked the device at startup
4. explain one failure-mode test clearly
5. point to the evidence that proves the project worked or failed honestly