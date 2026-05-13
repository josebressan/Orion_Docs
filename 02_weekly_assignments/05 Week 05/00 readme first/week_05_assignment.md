# Week 05 Assignment - Motors, Actuators & Control Logic

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 05  
**Assignment:** Build, validate, document, and explain a Motion Control Test Bench  
**Main Lab:** Motion Control Test Bench  
**Required Output:** A complete, reviewable GitHub repository with source code, power documentation, motion test evidence, troubleshooting notes, test logs, and a weekly report

---

## 1. Assignment Purpose

This assignment teaches the intern how to control physical motion with professional engineering habits.

The goal is not only to make an actuator move.

The goal is to practice a complete workflow:

```text
Choose -> Plan -> Power -> Control -> Test -> Troubleshoot -> Document -> Explain
```

A motor or servo that moves once is a starting point.

A system that starts safely, responds to input, reports control state, and documents repeatability is internship-ready engineering practice.

---

## 2. Career-Relevance Purpose

In a real internship, an engineer may ask:

- What actuator did you use?
- Why is it an actuator instead of a sensor?
- What powers it safely?
- Why not power the motor directly from a microcontroller pin?
- What command states exist?
- What evidence shows repeatable motion?

This assignment gives the intern practice answering those questions with code, power notes, logs, tests, and explanation instead of generic statements.

---

## 3. Learning Objectives

By completing this assignment, the intern will be able to:

1. Explain sensors versus actuators.
2. Control a servo or DC motor.
3. Explain PWM at a beginner engineering level.
4. Document the motor or servo power setup.
5. Create a safe startup state.
6. Implement input-driven motion control.
7. Test repeatability.
8. Document safety and motion evidence.

---

## 4. Required Materials and Tools

| Material or Tool | Required? | Purpose |
|---|---:|---|
| Microcontroller board | Yes | Runs the motion control logic. |
| Servo motor or DC motor | Yes | Provides the physical output. |
| Motor driver if using DC motor | Required for DC motor path | Supports safe control and current handling. |
| Breadboard | Yes | Supports quick wiring. |
| Jumper wires | Yes | Connects inputs, outputs, and control lines. |
| Potentiometer or buttons | Recommended | Provides input-driven control. |
| External power supply if needed | Recommended | Supports safer actuator operation. |
| Multimeter | Recommended | Helps confirm voltage and ground assumptions. |
| Arduino IDE or PlatformIO | Yes | Uploads and runs the firmware. |
| Git and GitHub | Yes | Track and host the project history. |

---

## 5. Required Concepts

The intern must complete or review these sessions before final submission:

1. Actuators, motion, and control signals.
2. PWM, servo, and DC motor control basics.
3. Power awareness, common ground, and motor safety.
4. Safe startup states and input-driven control.
5. Motion states, repeatability, and serial diagnostics.
6. Motor drivers, servo limits, and control logic.
7. Troubleshooting jitter, power, and direction failures.

---

## 6. Main Project: Motion Control Test Bench

Build a Motion Control Test Bench.

The system must control at least one actuator, respond to an input command, print serial diagnostics, include at least three control states, and document safe startup behavior and power setup.

### Functional requirements

| Requirement ID | Requirement |
|---|---|
| R-01 | The system must control at least one actuator. |
| R-02 | The actuator must respond to an input command. |
| R-03 | The system must print command and state information. |
| R-04 | The system must include at least three control states. |
| R-05 | A safe startup state must be defined and demonstrated. |
| R-06 | The power setup must be documented. |
| R-07 | Repeatable motion tests must be recorded. |
| R-08 | The build must avoid powering a motor directly from a microcontroller pin. |
| R-09 | Safety limits or assumptions must be documented. |
| R-10 | The repository must contain motion evidence. |
| R-11 | At least one troubleshooting record must be documented. |
| R-12 | The repository must contain a weekly report. |
| R-13 | The Git commit history must show meaningful checkpoints across planning, implementation, testing, and validation. |

---

## 7. Required Folder Structure

Create this structure in GitHub:

```text
orion-engineering-labs/
└── week_05_motors_and_control/
    ├── README.md
    ├── code/
    │   └── motion_control_test_bench/
    │       └── motion_control_test_bench.ino
    ├── diagrams/
    │   └── wiring_diagram.png
    ├── docs/
    │   ├── power_notes.md
    │   ├── control_logic_notes.md
    │   ├── motion_state_table.md
    │   ├── safety_limit_notes.md
    │   ├── debugging_notes.md
    │   └── git_commit_history.md
    ├── evidence/
    │   ├── evidence_index.md
    │   ├── setup_photo.jpg
    │   └── serial_diagnostics_capture.md
    ├── test_logs/
    │   └── motion_test_log.md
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
| 01 | `01_actuators_motion_and_control_signals.md` | Understand what physical behavior is being commanded. |
| 02 | `02_pwm_servo_and_dc_motor_control_basics.md` | Understand how the signal path controls motion. |
| 03 | `03_power_awareness_common_ground_and_motor_safety.md` | Plan the power setup and safety assumptions. |
| 04 | `04_safe_startup_states_and_input_driven_control.md` | Prevent unsafe startup behavior and design the input path. |
| 05 | `05_motion_states_repeatability_and_serial_diagnostics.md` | Make motion testable and reviewable. |
| 06 | `06_motor_drivers_servo_limits_and_control_logic.md` | Document limits, interfaces, and control logic. |
| 07 | `07_troubleshooting_jitter_power_and_direction_failures.md` | Diagnose real motion-control failures honestly. |

---

## 9. Step-by-Step Assignment Procedure

## Step 1 - Prepare the repository

Create the folder structure before wiring and coding.

### Evidence to save

```text
README.md
docs/git_commit_history.md
evidence/evidence_index.md
```

If Git is still new, use `03 templates/git_command_log_template.md` to create `docs/git_command_log.md` as optional support documentation while setting up and pushing the repository.

---

## Step 2 - Write the starting README and choose the actuator path

Before deep wiring or coding begins, create `README.md` so a reviewer can see the selected actuator, control path, safety assumptions, and evidence plan.

Include:

1. project title
2. week objective
3. board used
4. selected actuator
5. selected input method
6. initial control state plan
7. planned evidence files
8. completion status

### Evidence to save

```text
README.md
docs/control_logic_notes.md
```

---

## Step 3 - Document the power setup and safety assumptions

Write `docs/power_notes.md` and `docs/safety_limit_notes.md` before the main motion test.

### Evidence to save

```text
docs/power_notes.md
docs/safety_limit_notes.md
```

---

## Step 4 - Wire the actuator and input device

Capture the wiring diagram and setup photo.

### Evidence to save

```text
diagrams/wiring_diagram.png
evidence/setup_photo.jpg
```

---

## Step 5 - Create a safe startup state and basic motion control

Demonstrate a safe startup behavior before allowing normal motion.

### Evidence to save

```text
code/motion_control_test_bench/motion_control_test_bench.ino
evidence/serial_diagnostics_capture.md
```

---

## Step 6 - Add at least three control states and serial diagnostics

Document the control states and print readable command and state output.

### Evidence to save

```text
docs/motion_state_table.md
evidence/serial_diagnostics_capture.md
```

---

## Step 7 - Run repeatability tests

Run the same command multiple times and record whether behavior repeats consistently.

### Evidence to save

```text
test_logs/motion_test_log.md
```

---

## Step 8 - Document troubleshooting

Record at least one real troubleshooting case such as jitter, wrong pin, reversed direction, or unstable power.

### Evidence to save

```text
docs/debugging_notes.md
```

---

## Step 9 - Complete the weekly report

Explain not only what moved, but how the motion was controlled safely and how repeatability was evaluated.

### Evidence to save

```text
weekly_report.md
```

---

## 10. Required Test Cases

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Safe startup state works | Actuator begins in a controlled state |  |  |  |  |
| TC-02 | Minimum command works | Actuator responds to the low or minimum state |  |  |  |  |
| TC-03 | Middle command works | Intermediate state is visible and repeatable |  |  |  |  |
| TC-04 | Maximum command works | High or maximum state is visible and repeatable |  |  |  |  |
| TC-05 | Input changes actuator behavior | Motion changes when the input changes |  |  |  |  |
| TC-06 | Serial diagnostics print command and state | Output is readable without guessing |  |  |  |  |
| TC-07 | Repeatability test is completed | Same command produces similar behavior repeatedly |  |  |  |  |
| TC-08 | Power setup is documented and safe | Power notes match the real setup |  |  |  |  |

---

## 11. Required Validation

Before the week is considered complete, confirm all of the following:

1. An actuator is controlled successfully or the failure is documented honestly.
2. A safe startup state exists.
3. At least three control states are documented.
4. Serial diagnostics show command and state information.
5. The power setup is documented clearly.
6. Repeatable motion tests are recorded.
7. Safety limits or assumptions are documented.
8. The Git commit history shows meaningful progress from planning through validation.

---

## 12. Required Evidence

Required proof files:

1. `README.md`
2. `code/motion_control_test_bench/motion_control_test_bench.ino`
3. `diagrams/wiring_diagram.png`
4. `docs/power_notes.md`
5. `docs/control_logic_notes.md`
6. `docs/motion_state_table.md`
7. `docs/safety_limit_notes.md`
8. `docs/debugging_notes.md`
9. `docs/git_commit_history.md`
10. `evidence/evidence_index.md`
11. `evidence/setup_photo.jpg`
12. `evidence/serial_diagnostics_capture.md`
13. `test_logs/motion_test_log.md`
14. `weekly_report.md`

---

## 13. Required Deliverables

1. Week 05 README.
2. Source code.
3. Wiring diagram.
4. Power notes.
5. Control logic notes.
6. Motion state table.
7. Safety limit notes.
8. Motion test log.
9. Setup photo.
10. Troubleshooting notes.
11. Weekly report.
12. Git commit history.

---

## 14. Weekly Report Requirements

Create `weekly_report.md` with these sections:

1. Summary.
2. Technical concepts practiced.
3. Requirements.
4. Design description.
5. Power and safety approach.
6. Control states and diagnostics.
7. Build evidence.
8. Test results.
9. Troubleshooting.
10. Lessons learned.
11. Career connection.
12. Next week preparation.

---

## 15. Mentor Review Questions

1. What actuator did you use?
2. How is an actuator different from a sensor?
3. What does PWM do in this project?
4. Why not power a motor directly from a pin?
5. What was the safe startup state?
6. What evidence shows repeatable control?
7. How does this connect to robotics or embedded control work?

---

## 16. Intern Reflection Prompt

Write 150-250 words answering:

> This week I became a stronger engineering intern because...

The response must include specific technical details from this week. Avoid generic statements like "I learned a lot" or "it was interesting."

---

## 17. Stretch Challenges

Complete one stretch challenge if the core assignment is complete:

### Option 1

Create a smooth servo sweep.

### Option 2

Control motion using a Week 04 sensor.

### Option 3

Add an emergency stop button.

---

## 18. Interview Talking Point

> During Week 05, I built a motion control test bench, documented the power setup, implemented input-driven control states, printed diagnostics, and tested repeatability of actuator behavior.

---

## 19. Completion Criteria

Week 05 is complete only when:

- the main project works or the failure is honestly and clearly documented
- required evidence is saved in the repository
- test cases are completed or exceptions are explained
- troubleshooting notes are included
- the weekly report is complete
- the mentor review has been performed or simulated with honest self-review
- the intern can explain the work without reading directly from notes

---

## 20. Definition of Done

Week 05 is done when a reviewer can open the repository and understand:

1. what actuator was used
2. how it was powered and controlled
3. what startup and control states existed
4. what motion tests were run
5. what worked
6. what failed or needed adjustment
7. what the intern learned
8. how the work connects to motion-control engineering practice