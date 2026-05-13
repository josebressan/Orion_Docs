# Main Lab - Motion Control Test Bench

## Lab objective

Build a motion control system that safely commands one actuator, responds to an input signal, reports motion state, and records repeatability evidence.

## System requirements

1. Control at least one actuator.
2. Use input-driven motion control.
3. Print command and state information.
4. Include at least three control states.
5. Include a safe startup state.
6. Document the power setup.
7. Run repeatable motion tests.
8. Avoid powering a motor directly from a microcontroller pin.
9. Document safety limits.
10. Include README, code, diagrams, evidence, tests, and a weekly report.

## Required Repository Structure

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

## Step-by-Step Lab Procedure

## Step 1 - Prepare the repository and documentation files

Create the folder structure before wiring the actuator.

## Step 2 - Write the README and select the actuator path

Before deep wiring or coding begins, create `README.md` so a reviewer can see the selected actuator, input path, control states, and evidence plan.

## Step 3 - Document the power setup and safety assumptions

Write `power_notes.md` and `safety_limit_notes.md` before the main motion test.

## Step 4 - Wire the actuator and input device

Capture the wiring diagram and setup photo.

## Step 5 - Create safe startup behavior

Confirm the actuator begins in a controlled startup state.

## Step 6 - Build the control states and diagnostics

Print readable command and state information.

## Step 7 - Run repeatability tests

Run the same command multiple times and record consistency.

## Step 8 - Document troubleshooting

Record at least one real issue and the reasoning chain used to address it.

## Step 9 - Complete required validation artifacts

Before the final push, complete the required validation artifacts in this order:

1. fill in the diagnostics capture
2. fill in the motion test log
3. confirm the deliverable checklist

### Serial diagnostics capture template

Create `evidence/serial_diagnostics_capture.md`.

```markdown
# Week 05 Serial Diagnostics Capture

## Test Conditions

- Board:
- Actuator:
- Input control:
- Startup state:
- States tested:

## Output Sample

```text
Paste several startup and runtime lines here.
```

## Interpretation Notes

- Which lines prove startup behavior?
- Which lines prove the control states?
- Which lines prove the repeatability checks?
```

### Motion test log template

Create `test_logs/motion_test_log.md`.

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Safe startup state works | Actuator begins in a controlled state | | | | |
| TC-02 | Minimum command works | Actuator responds to the low or minimum state | | | | |
| TC-03 | Middle command works | Intermediate state is visible and repeatable | | | | |
| TC-04 | Maximum command works | High or maximum state is visible and repeatable | | | | |
| TC-05 | Input changes actuator behavior | Motion changes when the input changes | | | | |
| TC-06 | Serial diagnostics print command and state | Output is readable without guessing | | | | |
| TC-07 | Repeatability test is completed | Same command produces similar behavior repeatedly | | | | |
| TC-08 | Power setup is documented and safe | Power notes match the real setup | | | | |

### Deliverable checklist

Week 05 is complete only when the repository includes:

1. `README.md`
2. source code
3. wiring diagram
4. power notes
5. control logic notes
6. motion state table
7. safety limit notes
8. motion test log
9. setup photo
10. troubleshooting notes
11. evidence index
12. Git commit history
13. weekly report

## Lab Submission Rule

The lab is not complete until the intern has code, power documentation, motion evidence, repeatability results, troubleshooting notes, and a weekly report.

Motion without safe control discipline is not internship-ready work.