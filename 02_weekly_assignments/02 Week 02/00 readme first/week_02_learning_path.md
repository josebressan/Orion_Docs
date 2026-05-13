# Week 02 Learning Path — Programming for Engineers & Serial Sensor Console

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 02  
**Main Lab:** Serial Sensor Console  
**Purpose:** Guide the intern through the correct order of learning, build work, validation, documentation, debugging, and explanation.

---

## 1. How to Use This Learning Path

This learning path is the recommended workflow for completing Week 02.

The intern should not jump directly into code and hope it works. The intern should first understand what the inputs mean, decide how the program should be structured, wire the system carefully, observe the serial output, test it intentionally, debug with evidence, and then document the work clearly.

Every major concept should follow this cycle:

```text
Understand → Plan → Build → Observe → Test → Debug → Document → Explain
```

The goal is not only to produce working output.

The goal is to build professional habits around software behavior and hardware interaction.

---

## 2. Weekly Learning Outcomes

By the end of Week 02, the intern should be able to:

1. Explain how serial communication supports debugging and engineering visibility.
2. Read analog and digital inputs from simple components.
3. Interpret ADC values and estimate voltage using board-specific assumptions.
4. Decide how to implement pull-up or pull-down button logic.
5. Write at least two clear custom functions.
6. Convert raw input data into readable labeled output.
7. Classify analog readings into meaningful state bands.
8. Capture structured serial evidence.
9. Document at least one debugging case using a professional troubleshooting flow.
10. Explain the project clearly in a mentor review or internship conversation.

---

## 3. Phase-Based Weekly Flow

## Phase 1 — Orientation and Repository Setup

**Recommended time:** 1–2 hours  
**Primary files:** `README.md`, `sessions/01_programming_as_engineering_workflow.md`

### Goals

- Understand the Week 02 mission.
- Create the repository structure before the build starts.
- Decide what evidence files will be produced.

### Required actions

1. Read `README.md`.
2. Read `sessions/01_programming_as_engineering_workflow.md`.
3. Create the repository folders for code, diagrams, docs, evidence, test logs, and the weekly report.
4. Create placeholder files for the core evidence set.
5. If Git is still new, use `03 templates/git_command_log_template.md` to create `docs/git_command_log.md` as optional support documentation.
6. Make the first meaningful Git commit.

### Evidence to save

```text
README.md
docs/git_commit_history.md
evidence/evidence_index.md
optional docs/git_command_log.md
```

### Pause and verify

Before moving forward, the intern should be able to explain:

- What problem does the Serial Sensor Console solve?
- Why are evidence files created before the final build is complete?
- What will count as proof this week?

---

## Phase 2 — Serial Communication and Input Foundations

**Recommended time:** 3–4 hours  
**Primary files:** `sessions/02_serial_communication_and_baud_rate.md`, `sessions/03_analog_input_and_adc.md`, `sessions/04_digital_input_and_button_logic.md`

### Goals

- Understand how the board communicates with the computer.
- Understand how analog and digital inputs differ.
- Decide how the button logic will be wired and read.

### Required actions

1. Start a simple serial connection and confirm readable output.
2. Review the ADC range for the selected board.
3. Wire the potentiometer or analog source.
4. Wire the button using either external pull-down or internal pull-up logic.
5. Record the chosen input logic in the README or notes.

### Evidence to save

```text
evidence/serial_monitor_screenshot.png
docs/adc_voltage_notes.md
README.md
```

### Pause and verify

The intern should be able to answer:

- What happens if the baud rate does not match?
- What does an ADC number represent?
- Why can a floating digital input produce unreliable readings?

---

## Phase 3 — Structured Code Planning

**Recommended time:** 2–3 hours  
**Primary files:** `sessions/05_structured_code_and_functions.md`

### Goals

- Organize the program before it becomes messy.
- Decide what the custom functions should do.

### Required actions

1. Choose at least two custom functions.
2. Define the purpose of each function.
3. Decide what data each function needs and returns.
4. Create the function notes document.

### Evidence to save

```text
docs/function_design_notes.md
code/serial_sensor_console/serial_sensor_console.ino
```

### Pause and verify

The intern should be able to explain:

- Why is repeated code harder to debug?
- What is the purpose of each function?
- Which function reads data and which function interprets it?

---

## Phase 4 — Build the Serial Sensor Console

**Recommended time:** 3–5 hours  
**Primary files:** `sessions/06_labeled_output_voltage_estimation_and_state_classification.md`, `02 labs/lab_01_serial_sensor_console.md`

### Goals

- Build the core system.
- Print labeled output that is easy to read.
- Estimate voltage and classify the analog reading.

### Required actions

1. Read the analog input.
2. Read the digital input.
3. Estimate voltage using the board-specific reference assumption.
4. Classify the analog value into LOW, NORMAL, or HIGH.
5. Print a readable status line that includes the analog reading, voltage estimate, zone, and button state.
6. Capture at least 20 lines of serial output.

### Evidence to save

```text
code/serial_sensor_console/serial_sensor_console.ino
evidence/serial_monitor_output_capture.md
diagrams/wiring_diagram.png
evidence/breadboard_photo.jpg
```

### Pause and verify

The intern should be able to explain:

- How is the voltage estimate calculated?
- Why were those threshold values chosen?
- What should the serial output look like when the potentiometer moves or the button changes state?

---

## Phase 5 — Testing and Debugging

**Recommended time:** 2–4 hours  
**Primary files:** `sessions/07_debugging_with_engineering_evidence.md`, `03 templates/test_log_template.md`, `03 templates/troubleshooting_log_template.md`

### Goals

- Test the system intentionally.
- Document at least one real or intentional bug.
- Use evidence to confirm the fix.

### Required actions

1. Run all required test cases.
2. Create one debugging scenario if the system behaves correctly on the first attempt.
3. Record the troubleshooting flow using problem, observation, hypothesis, test, result, fix, and lesson learned.
4. Confirm the serial output reflects the fix.

### Evidence to save

```text
test_logs/test_log.md
docs/debugging_notes.md
evidence/serial_monitor_output_capture.md
```

### Pause and verify

The intern should be able to answer:

- What exactly failed?
- What observation changed the debugging direction?
- What evidence proves the fix worked?

---

## Phase 6 — Evidence and Documentation

**Recommended time:** 2–3 hours  
**Primary files:** `03 templates/evidence_index_template.md`, `03 templates/weekly_report_template.md`

### Goals

- Organize proof so another person can review it.
- Convert notes into a professional weekly report.

### Required actions

1. Update the evidence index.
2. Confirm each requirement has a matching proof item.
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

- Which evidence file proves each major requirement?
- Can a reviewer understand the program without running it?
- Is the report specific enough to support an interview conversation?

---

## Phase 7 — Mentor Review and Reflection

**Recommended time:** 1–2 hours  
**Primary files:** `04 rubrics/week_02_rubric.md`, `week_02_assignment.md`

### Goals

- Evaluate the work honestly.
- Practice technical explanation.
- Close the week with reflection and readiness for the next step.

### Required actions

1. Review the work using the rubric.
2. Answer the mentor review questions from `week_02_assignment.md`.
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

1. explain the difference between analog and digital input
2. explain how the program estimates voltage
3. show where the two custom functions appear in the code
4. explain one debugging case clearly
5. point to the evidence that proves the project worked