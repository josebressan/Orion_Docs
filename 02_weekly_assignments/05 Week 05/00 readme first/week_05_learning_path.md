# Week 05 Learning Path - Motors, Actuators & Control Logic

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 05  
**Main Lab:** Motion Control Test Bench  
**Purpose:** Guide the intern through actuator selection, power planning, safe startup behavior, control logic, repeatability testing, and evidence-driven reporting.

---

## 1. How to Use This Learning Path

This learning path is the recommended workflow for completing Week 05.

The intern should not start by moving the actuator immediately.

The intern should first understand the actuator type, document power and safety assumptions, define the startup state, and only then add motion control logic and repeatability testing.

Every major concept should follow this cycle:

```text
Understand -> Plan -> Wire -> Control -> Test -> Troubleshoot -> Document -> Explain
```

---

## 2. Weekly Learning Outcomes

By the end of Week 05, the intern should be able to:

1. Explain sensors versus actuators.
2. Control a servo or DC motor safely.
3. Explain PWM at a beginner engineering level.
4. Document the power setup and common ground assumptions.
5. Define and demonstrate a safe startup state.
6. Implement at least three motion or control states.
7. Test repeatability.
8. Explain risks, limits, and troubleshooting observations.

---

## 3. Phase-Based Weekly Flow

## Phase 1 - Orientation and Actuator Selection

**Recommended time:** 1-2 hours  
**Primary files:** `README.md`, `01_actuators_motion_and_control_signals.md`

### Goals

- Select the actuator path.
- Understand what the actuator changes physically.

### Required actions

1. Read `README.md`.
2. Read `01_actuators_motion_and_control_signals.md`.
3. Choose servo or DC motor path.
4. Start the README and control notes.

### Evidence to save

```text
README.md
docs/control_logic_notes.md
```

---

## Phase 2 - Power and Safety Planning

**Recommended time:** 1-2 hours  
**Primary files:** `02_pwm_servo_and_dc_motor_control_basics.md`, `03_power_awareness_common_ground_and_motor_safety.md`

### Goals

- Understand the control signal path.
- Document safe power assumptions.

### Required actions

1. Document the actuator type and control method.
2. Write `docs/power_notes.md`.
3. Write `docs/safety_limit_notes.md`.

### Evidence to save

```text
docs/power_notes.md
docs/safety_limit_notes.md
```

---

## Phase 3 - Wiring and Startup Behavior

**Recommended time:** 2-3 hours  
**Primary files:** `04_safe_startup_states_and_input_driven_control.md`

### Goals

- Wire the actuator safely.
- Create a safe startup state.

### Required actions

1. Wire the actuator and input device.
2. Capture the wiring diagram and setup photo.
3. Confirm the startup state before free movement.

### Evidence to save

```text
diagrams/wiring_diagram.png
evidence/setup_photo.jpg
evidence/serial_diagnostics_capture.md
```

---

## Phase 4 - Control Logic and Motion States

**Recommended time:** 2-4 hours  
**Primary files:** `05_motion_states_repeatability_and_serial_diagnostics.md`, `06_motor_drivers_servo_limits_and_control_logic.md`

### Goals

- Build input-driven motion control.
- Document control states and limits.

### Required actions

1. Create at least three motion states.
2. Add serial diagnostics.
3. Create the motion state table.

### Evidence to save

```text
code/motion_control_test_bench/motion_control_test_bench.ino
docs/motion_state_table.md
evidence/serial_diagnostics_capture.md
```

---

## Phase 5 - Repeatability and Validation

**Recommended time:** 2-3 hours  
**Primary files:** `05_motion_states_repeatability_and_serial_diagnostics.md`

### Goals

- Test repeated behavior.
- Record motion evidence.

### Required actions

1. Run the same command at least five times.
2. Record whether behavior was repeatable.
3. Complete `test_logs/motion_test_log.md`.

### Evidence to save

```text
test_logs/motion_test_log.md
evidence/serial_diagnostics_capture.md
```

---

## Phase 6 - Troubleshooting and Documentation

**Recommended time:** 2-3 hours  
**Primary files:** `07_troubleshooting_jitter_power_and_direction_failures.md`

### Goals

- Document at least one real troubleshooting case.
- Finish the evidence package.

### Required actions

1. Write `docs/debugging_notes.md`.
2. Update the evidence index.
3. Finish the weekly report.

### Evidence to save

```text
docs/debugging_notes.md
evidence/evidence_index.md
weekly_report.md
```

---

## 4. Final Readiness Checkpoint

Before Week 05 is considered complete, the intern should be able to:

1. explain the actuator type and control signal path
2. show the documented power setup and safety assumptions
3. explain the startup state and control states
4. discuss repeatability evidence
5. point to the files that prove the work was done honestly and safely