# Week 02 — Programming for Engineers & Serial Sensor Console

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 02  
**Theme:** Programming for engineers, structured code, debugging, and serial communication  
**Main Lab:** Serial Sensor Console  
**Audience:** Engineering interns preparing for electrical engineering, embedded systems, robotics, controls, automation, or related technical internships  
**Delivery Standard:** Mentor-guided, beginner-friendly, evidence-driven, technically explainable, and internship-ready

---

## 1. Week Mission

This week teaches the intern how to use programming as an engineering tool rather than as a code-only exercise.

The intern will build a Serial Sensor Console that reads one analog input and one digital input, organizes the logic into clear functions, prints labeled diagnostic output, captures evidence from the Serial Monitor, documents at least one debugging scenario, and explains the final behavior clearly.

The visible result is simple: the Serial Monitor prints values and states.

The professional result is stronger: the intern learns how to design readable logic, reason about inputs, test assumptions, capture diagnostic output, and communicate software behavior with engineering discipline.

By the end of the week, the intern should be able to say:

> "I built a Serial Sensor Console that reads analog and digital inputs, estimates voltage, classifies analog values, prints structured serial output, organizes the logic into reusable functions, documents debugging evidence, and explains the system clearly enough for a mentor review or internship discussion."

---

## 2. Why This Week Matters Professionally

Real engineering interns are often asked to inspect signals, print diagnostics, organize code clearly, and explain what the data means.

A program that runs is not enough. A useful engineering program must also be understandable, testable, debuggable, and reviewable.

This week builds habits that support later work in:

- embedded firmware
- controls and automation
- sensor integration
- test engineering
- lab debugging
- technical interviews

---

## 3. Required Week Structure

The Week 02 work package is organized as a modular Markdown delivery.

```text
02 Week 02/
├── 00 readme first/
│   ├── PACKAGE_MANIFEST.md
│   ├── README.md
│   ├── week_02_learning_path.md
│   └── week_02_assignment.md
├── 01 sessions/
│   ├── 01_programming_as_engineering_workflow.md
│   ├── 02_serial_communication_and_baud_rate.md
│   ├── 03_analog_input_and_adc.md
│   ├── 04_digital_input_and_button_logic.md
│   ├── 05_structured_code_and_functions.md
│   ├── 06_labeled_output_voltage_estimation_and_state_classification.md
│   └── 07_debugging_with_engineering_evidence.md
├── 02 labs/
│   └── lab_01_serial_sensor_console.md
├── 03 templates/
│   ├── evidence_index_template.md
│   ├── function_design_notes_template.md
│   ├── git_command_log_template.md
│   ├── git_commit_history_template.md
│   ├── serial_output_capture_template.md
│   ├── test_log_template.md
│   ├── troubleshooting_log_template.md
│   └── weekly_report_template.md
├── 04 rubrics/
│   └── week_02_rubric.md
└── 05 references/
    └── week_02_references.md
```

This README is the navigation map. The sessions teach the concepts. The lab defines the build. The templates make the documentation repeatable. The rubric defines the quality bar.

---

## 4. Required Sessions

Complete the sessions in order.

| Session | Title | Primary Outcome |
|---:|---|---|
| 01 | Programming as Engineering Workflow | Treat code as a tool for observation, structure, and decision-making. |
| 02 | Serial Communication and Baud Rate | Understand how the board sends readable diagnostic output to a computer. |
| 03 | Analog Input and ADC | Read changing voltage as numeric sensor data. |
| 04 | Digital Input and Button Logic | Read stable HIGH and LOW states and reason about pull-up or pull-down behavior. |
| 05 | Structured Code and Functions | Organize repeated logic into readable, reusable code blocks. |
| 06 | Labeled Output, Voltage Estimation, and State Classification | Turn raw values into interpretable engineering output. |
| 07 | Debugging with Engineering Evidence | Diagnose issues using observations, tests, and proof instead of guessing. |

---

## 5. Required Lab

The required lab is:

```text
02 labs/lab_01_serial_sensor_console.md
```

The intern must build a Serial Sensor Console that satisfies the following:

1. Reads one analog input.
2. Reads one digital input.
3. Prints labeled values to the Serial Monitor.
4. Estimates voltage or explains the board-specific interpretation clearly.
5. Classifies analog readings into LOW, NORMAL, or HIGH.
6. Uses at least two custom functions.
7. Captures serial evidence.
8. Documents one debugging scenario.
9. Uses at least three meaningful Git commits.
10. Includes a weekly report.

---

## 6. Required Evidence

Every major claim must be supported by a file, screenshot, or code artifact.

Required evidence files:

```text
README.md
code/serial_sensor_console/serial_sensor_console.ino
diagrams/wiring_diagram.png
evidence/evidence_index.md
evidence/breadboard_photo.jpg
evidence/serial_monitor_screenshot.png
evidence/serial_monitor_output_capture.md
docs/adc_voltage_notes.md
docs/debugging_notes.md
docs/function_design_notes.md
docs/git_commit_history.md
test_logs/test_log.md
weekly_report.md
```

Recommended supporting evidence:

```text
short video of live serial output behavior
annotated diagram showing analog and digital pin assignments
extra serial captures showing LOW, NORMAL, and HIGH zones
optional docs/git_command_log.md when Git is still new or setup problems appear
```

Use the evidence index table format from the templates folder.

---

## 7. Required Repository Structure for Intern Work

The intern should create this working structure:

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

## 8. Recommended Sequence

1. Read this README.
2. Follow `week_02_learning_path.md`.
3. Complete each session in order.
4. Create the repository structure before building.
5. If Git is still new, use the Git command log template while setting up the repository.
6. Complete the lab.
7. Capture serial evidence while the system is running.
8. Record the debugging case and test results.
9. Update the evidence index.
10. Complete the weekly report.
11. Perform mentor or self-review using the rubric.
12. Prepare the interview explanation.

---

## 9. Estimated Time Commitment

Recommended time for Week 02:

| Phase | Estimated Time |
|---|---:|
| Orientation and repository setup | 1–2 hours |
| Core programming and communication sessions | 4–6 hours |
| Input wiring and code implementation | 3–5 hours |
| Testing and debugging | 2–4 hours |
| Evidence capture and reporting | 2–4 hours |
| Review and reflection | 1–2 hours |

Total recommended time: **13–23 hours**.

Interns who are new to functions, serial tools, or input wiring may need the upper end of that range.

---

## 10. Completion Criteria

Week 02 is complete only when:

1. The Serial Sensor Console works or the failure is honestly documented.
2. The code reads one analog input and one digital input.
3. Serial output is labeled and understandable.
4. The code uses at least two meaningful custom functions.
5. LOW, NORMAL, and HIGH logic is implemented or clearly documented if hardware limits change the thresholds.
6. Serial evidence is captured and stored in the repository.
7. At least one debugging entry is recorded.
8. Test cases are completed or exceptions are explained.
9. The weekly report is complete.
10. The intern can explain the project without reading directly from notes.

---

## 11. Closing Direction

This week is where the program begins to shift from simple output control to code that reads the world, interprets signals, and communicates decisions.

That transition matters.

It is the beginning of treating firmware as an engineering instrument.