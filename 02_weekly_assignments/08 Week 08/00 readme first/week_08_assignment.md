# Week 08 Assignment - System Integration & Smart Device Prototype

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 08  
**Assignment:** Build, validate, document, and explain an Integrated Smart Device Prototype  
**Main Lab:** Integrated Smart Device Prototype  
**Required Output:** A complete, reviewable GitHub repository with source code, architecture and state documentation, integration evidence, troubleshooting notes, test logs, and a weekly report

---

## 1. Assignment Purpose

This assignment teaches the intern how to integrate multiple subsystems into one coherent embedded prototype.

The goal is not only to connect separate features.

The goal is to practice a complete workflow:

```text
Define -> Structure -> Integrate -> Test -> Troubleshoot -> Document -> Explain
```

Separate subsystems that work alone are a starting point.

An integrated prototype with startup diagnostics, named states, integration tests, and documented limitations is internship-ready engineering practice.

---

## 2. Career-Relevance Purpose

In a real internship, an engineer may ask:

- What are the subsystems?
- How do they communicate?
- What startup and alert states exist?
- What integration step was hardest?
- What failure mode did you test?
- What limitation matters most?

This assignment gives the intern practice answering those questions with architecture notes, state tables, test logs, and explanation instead of only a demo.

---

## 3. Learning Objectives

By completing this assignment, the intern will be able to:

1. Combine multiple subsystems.
2. Define interfaces between components.
3. Manage at least three system states.
4. Create architecture and state documentation.
5. Test integrated behavior.
6. Identify integration failures.
7. Document limitations.
8. Prepare capstone direction.

---

## 4. Required Materials and Tools

| Material or Tool | Required? | Purpose |
|---|---:|---|
| Microcontroller board | Yes | Hosts the integrated prototype. |
| At least one sensor | Yes | Provides system input. |
| At least one output indicator | Yes | Provides visible system response. |
| Optional actuator | Optional | Adds motion behavior if the concept requires it. |
| Breadboard and jumper wires | Yes | Support prototype wiring. |
| Power source as needed | Yes | Supports stable integrated behavior. |
| Git and GitHub | Yes | Track project progress and documentation quality. |

---

## 5. Required Concepts

The intern must complete or review these sessions before final submission:

1. Subsystems, interfaces, and integration planning.
2. System states, startup, and error behavior.
3. Architecture and data-control flow documentation.
4. Incremental integration and subsystem validation.
5. Alert logic, outputs, and state transitions.
6. Integration testing, demo evidence, and limitations.
7. Troubleshooting integration failures and recovery behavior.

---

## 6. Main Project: Integrated Smart Device Prototype

Build an Integrated Smart Device Prototype.

### Functional requirements

| Requirement ID | Requirement |
|---|---|
| R-01 | The system must include at least two subsystems. |
| R-02 | The system must read at least one sensor. |
| R-03 | The system must produce at least one output. |
| R-04 | The system must include at least three system states. |
| R-05 | The system must include startup diagnostics. |
| R-06 | The system must include alert or threshold behavior. |
| R-07 | Integration tests must be recorded. |
| R-08 | Known limitations must be documented. |
| R-09 | The repository must contain demo evidence. |
| R-10 | At least one troubleshooting record must be documented. |
| R-11 | The repository must contain a weekly report. |
| R-12 | The Git commit history must show meaningful checkpoints across subsystem planning, integration, testing, and validation. |

---

## 7. Required Folder Structure

Create this structure in GitHub:

```text
orion-engineering-labs/
└── week_08_system_integration/
    ├── README.md
    ├── code/
    │   └── integrated_smart_device_prototype/
    │       └── integrated_smart_device_prototype.ino
    ├── diagrams/
    │   ├── architecture_diagram.png
    │   └── wiring_diagram.png
    ├── docs/
    │   ├── subsystem_table.md
    │   ├── interface_table.md
    │   ├── state_table.md
    │   ├── known_limitations.md
    │   ├── debugging_notes.md
    │   └── git_commit_history.md
    ├── evidence/
    │   ├── evidence_index.md
    │   ├── startup_diagnostics_capture.md
    │   └── demo_capture.md
    ├── test_logs/
    │   └── integration_test_log.md
    └── weekly_report.md
```

Optional Git onboarding support file:

```text
docs/git_command_log.md
```

---

## 8. Required Session Set

| Session | File | Primary use in this assignment |
|---:|---|---|
| 01 | `01_subsystems_interfaces_and_integration_planning.md` | Define the main system parts. |
| 02 | `02_system_states_startup_and_error_behavior.md` | Define startup, normal, alert, and error behavior. |
| 03 | `03_architecture_and_data_control_flow_documentation.md` | Explain how data and control move through the prototype. |
| 04 | `04_incremental_integration_and_subsystem_validation.md` | Integrate the system in stages. |
| 05 | `05_alert_logic_outputs_and_state_transitions.md` | Connect state transitions to visible behavior. |
| 06 | `06_integration_testing_demo_evidence_and_limitations.md` | Validate the full prototype and capture evidence. |
| 07 | `07_troubleshooting_integration_failures_and_recovery_behavior.md` | Diagnose failures that appear during integration. |

---

## 9. Step-by-Step Assignment Procedure

## Step 1 - Select the integrated prototype concept

Write a short problem statement and choose the prototype direction.

### Evidence to save

```text
README.md
docs/subsystem_table.md
```

---

## Step 2 - Define the subsystems and interfaces

Create the subsystem table, interface table, and architecture notes.

### Evidence to save

```text
docs/subsystem_table.md
docs/interface_table.md
diagrams/architecture_diagram.png
```

---

## Step 3 - Define the system states

Create the state table and startup behavior notes.

### Evidence to save

```text
docs/state_table.md
evidence/startup_diagnostics_capture.md
```

---

## Step 4 - Integrate the subsystems incrementally

Validate smaller pieces before combining the full system.

### Evidence to save

```text
code/integrated_smart_device_prototype/integrated_smart_device_prototype.ino
test_logs/integration_test_log.md
```

---

## Step 5 - Add alert logic and output behavior

Use one threshold or state transition to trigger visible behavior.

### Evidence to save

```text
docs/state_table.md
test_logs/integration_test_log.md
```

---

## Step 6 - Capture demo evidence and document limitations

Show the integrated prototype in operation and record what still needs improvement.

### Evidence to save

```text
evidence/demo_capture.md
docs/known_limitations.md
```

---

## Step 7 - Document troubleshooting and complete the weekly report

Write at least one real integration failure note and finish the weekly report.

### Evidence to save

```text
docs/debugging_notes.md
weekly_report.md
```

---

## 10. Required Test Cases

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Startup diagnostics reported | System announces startup and subsystem health |  |  |  |  |
| TC-02 | Sensor subsystem works | Input reading behaves as expected |  |  |  |  |
| TC-03 | Output subsystem works | Output responds to logic or state |  |  |  |  |
| TC-04 | Normal state works | The prototype operates in its intended baseline mode |  |  |  |  |
| TC-05 | Alert state triggers at threshold | Output or state changes when required |  |  |  |  |
| TC-06 | Failure behavior is detected or documented | A failure condition is visible or explained |  |  |  |  |
| TC-07 | Integrated behavior connects input to output | The combined system behavior is coherent |  |  |  |  |
| TC-08 | Demo evidence is captured | Reviewable demo proof exists |  |  |  |  |

---

## 11. Required Validation

Before the week is considered complete, confirm all of the following:

1. At least two subsystems are integrated.
2. At least one sensor and one output are active.
3. At least three system states are defined.
4. Startup diagnostics are captured.
5. Integration tests are recorded.
6. Alert behavior is documented.
7. Known limitations are documented.
8. The Git commit history shows meaningful progress from subsystem planning through validation.

---

## 12. Required Evidence

Required proof files:

1. `README.md`
2. `code/integrated_smart_device_prototype/integrated_smart_device_prototype.ino`
3. `diagrams/architecture_diagram.png`
4. `diagrams/wiring_diagram.png`
5. `docs/subsystem_table.md`
6. `docs/interface_table.md`
7. `docs/state_table.md`
8. `docs/known_limitations.md`
9. `docs/debugging_notes.md`
10. `docs/git_commit_history.md`
11. `evidence/evidence_index.md`
12. `evidence/startup_diagnostics_capture.md`
13. `evidence/demo_capture.md`
14. `test_logs/integration_test_log.md`
15. `weekly_report.md`

---

## 13. Required Deliverables

1. Week 08 README.
2. Source code.
3. System architecture diagram.
4. Wiring diagram.
5. State diagram or table.
6. Subsystem interface table.
7. Known limitations document.
8. Integration test log.
9. Demo evidence.
10. Troubleshooting notes.
11. Weekly report.
12. Git commit history.

---

## 14. Weekly Report Requirements

Create `weekly_report.md` with these sections:

1. Summary.
2. Technical concepts practiced.
3. Requirements.
4. Prototype and subsystem design.
5. Build evidence.
6. Test results.
7. Troubleshooting.
8. Known limitations.
9. Lessons learned.
10. Career connection.
11. Next week preparation.

---

## 15. Mentor Review Questions

1. What problem does the prototype solve?
2. What are the subsystems?
3. How do they communicate?
4. What are the system states?
5. Which integration step was hardest?
6. What failure mode did you test?
7. What should become the capstone focus?

---

## 16. Intern Reflection Prompt

Write 150-250 words answering:

> This week I became a stronger engineering intern because...

The response must include specific technical details from this week. Avoid generic statements like "I learned a lot" or "it was interesting."

---

## 17. Stretch Challenges

Complete one stretch challenge if the core assignment is complete:

### Option 1

Add a mode button.

### Option 2

Add remote dashboard integration.

### Option 3

Sketch or describe an enclosure concept.

---

## 18. Interview Talking Point

> During Week 08, I integrated sensors, outputs, control logic, and system states into a smart device prototype, tested subsystems individually, and documented integrated behavior with architecture and state diagrams.

---

## 19. Completion Criteria

Week 08 is complete only when:

- the integrated prototype works or the failure is honestly and clearly documented
- required evidence is saved in the repository
- integration tests are completed or exceptions are explained
- troubleshooting notes are included
- known limitations are documented
- the weekly report is complete
- the intern can explain the system without reading directly from notes

---

## 20. Definition of Done

Week 08 is done when a reviewer can open the repository and understand:

1. what problem the prototype addresses
2. what subsystems exist
3. how the subsystems interact
4. what states govern the system
5. what tests were run
6. what worked
7. what limitations remained
8. what the intern learned
9. how the work prepares the capstone direction