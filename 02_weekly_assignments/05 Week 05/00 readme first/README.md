# Week 05 - Motors, Actuators & Control Logic

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 05  
**Theme:** Motion, actuation, power awareness, and control logic  
**Main Lab:** Motion Control Test Bench  
**Audience:** Engineering interns preparing for embedded systems, robotics, controls, automation, mechatronics, or related technical internships  
**Delivery Standard:** Mentor-guided, beginner-friendly, evidence-driven, technically explainable, and internship-ready

---

## 1. Week Mission

This week teaches the intern how to control motion in a way that is electrically safe, software-driven, and easy to explain.

The intern will build a Motion Control Test Bench that controls one actuator, responds to an input command, reports control state through serial diagnostics, uses at least three control states, documents safe startup behavior, and records repeatability evidence.

The visible result is practical: a servo or motor moves under software control.

The professional result is deeper: the intern learns to think about power limits, safe startup states, PWM, common ground, repeatability, and why actuator systems need more than a quick wiring success.

By the end of the week, the intern should be able to say:

> "I built a motion control test bench that safely controlled an actuator, responded to an input command, reported motion state in serial diagnostics, documented the power setup, and tested repeatability across multiple motion commands."

---

## 2. Why This Week Matters Professionally

Actuators create physical change, so they create both engineering opportunity and engineering risk.

An intern who can explain safe startup behavior, power separation, motion states, and repeatable test results is closer to real embedded and robotics work than someone who only makes a servo move once.

This week supports later work in:

- robotics
- mechatronics
- motion control
- industrial automation
- product prototyping
- hardware-software integration

---

## 3. Required Week Structure

The Week 05 work package is organized as a modular Markdown delivery.

```text
05 Week 05/
├── 00 readme first/
│   ├── PACKAGE_MANIFEST.md
│   ├── README.md
│   ├── week_05_learning_path.md
│   └── week_05_assignment.md
├── 01 sessions/
│   ├── 01_actuators_motion_and_control_signals.md
│   ├── 02_pwm_servo_and_dc_motor_control_basics.md
│   ├── 03_power_awareness_common_ground_and_motor_safety.md
│   ├── 04_safe_startup_states_and_input_driven_control.md
│   ├── 05_motion_states_repeatability_and_serial_diagnostics.md
│   ├── 06_motor_drivers_servo_limits_and_control_logic.md
│   └── 07_troubleshooting_jitter_power_and_direction_failures.md
├── 02 labs/
│   └── lab_01_motion_control_test_bench.md
├── 03 templates/
│   ├── control_logic_notes_template.md
│   ├── evidence_index_template.md
│   ├── git_command_log_template.md
│   ├── git_commit_history_template.md
│   ├── motion_state_table_template.md
│   ├── motion_test_log_template.md
│   ├── power_notes_template.md
│   ├── safety_limit_notes_template.md
│   ├── serial_diagnostics_capture_template.md
│   ├── troubleshooting_log_template.md
│   └── weekly_report_template.md
├── 04 rubrics/
│   └── week_05_rubric.md
└── 05 references/
    └── week_05_references.md
```

---

## 4. Required Sessions

Complete the sessions in order.

| Session | Title | Primary Outcome |
|---:|---|---|
| 01 | Actuators, Motion, and Control Signals | Understand what makes an actuator different from a sensor. |
| 02 | PWM, Servo, and DC Motor Control Basics | Understand the control signal paths. |
| 03 | Power Awareness, Common Ground, and Motor Safety | Document safe power assumptions before motion begins. |
| 04 | Safe Startup States and Input-Driven Control | Prevent unsafe or confusing startup behavior. |
| 05 | Motion States, Repeatability, and Serial Diagnostics | Turn movement into a testable and reviewable system. |
| 06 | Motor Drivers, Servo Limits, and Control Logic | Understand limits, interfaces, and state behavior. |
| 07 | Troubleshooting Jitter, Power, and Direction Failures | Diagnose common actuator failures with evidence. |

---

## 5. Required Lab

The required lab is:

```text
02 labs/lab_01_motion_control_test_bench.md
```

The intern must build a Motion Control Test Bench that satisfies the following:

1. Controls at least one actuator.
2. Uses input-driven motion control.
3. Prints command and state information.
4. Includes at least three control states.
5. Includes a safe startup state.
6. Documents the power setup.
7. Runs repeatable motion tests.
8. Avoids powering a motor directly from a microcontroller pin.

---

## 6. Required Evidence

Every major claim must be supported by a file, screenshot, or code artifact.

Required evidence files:

```text
README.md
code/motion_control_test_bench/motion_control_test_bench.ino
diagrams/wiring_diagram.png
docs/power_notes.md
docs/control_logic_notes.md
docs/motion_state_table.md
docs/safety_limit_notes.md
docs/debugging_notes.md
docs/git_commit_history.md
evidence/evidence_index.md
evidence/setup_photo.jpg
evidence/serial_diagnostics_capture.md
test_logs/motion_test_log.md
weekly_report.md
```

Recommended supporting evidence:

```text
optional demo video showing motion states
optional docs/git_command_log.md when Git is still new or setup problems appear
```

---

## 7. Required Repository Structure for Intern Work

The intern should create this working structure:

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

## 8. Recommended Sequence

1. Read this README.
2. Follow `week_05_learning_path.md`.
3. Complete each session in order.
4. Create the repository structure before wiring the actuator.
5. If Git is still new, use the Git command log template while setting up the repository.
6. Complete the lab.
7. Record repeatable motion tests.
8. Update the evidence index.
9. Complete the weekly report.
10. Perform mentor or self-review using the rubric.

---

## 9. Estimated Time Commitment

Recommended time for Week 05:

| Phase | Estimated Time |
|---|---:|
| Orientation and power planning | 1-2 hours |
| Actuator wiring and bring-up | 2-4 hours |
| Control logic and serial diagnostics | 3-5 hours |
| Repeatability testing | 2-3 hours |
| Documentation and review | 2-4 hours |

Total recommended time: **10-18 hours**.

---

## 10. Completion Criteria

Week 05 is complete only when:

1. The actuator responds to command input or the failure is honestly documented.
2. A safe startup state exists.
3. At least three motion or control states are documented.
4. Serial diagnostics show command and state information.
5. The power setup is documented clearly.
6. Repeatable motion tests are recorded.
7. Safety limits or assumptions are documented.
8. The weekly report is complete.
9. The intern can explain how signals created physical motion and what risks had to be managed.

---

## 11. Closing Direction

This week turns code into motion.

That makes safety, power awareness, repeatability, and startup behavior part of the engineering result, not side notes.