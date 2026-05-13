# Week 08 Learning Path - System Integration & Smart Device Prototype

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 08  
**Main Lab:** Integrated Smart Device Prototype  
**Purpose:** Guide the intern through subsystem planning, state design, incremental integration, integration testing, demo capture, and limitation documentation.

---

## 1. How to Use This Learning Path

This learning path is the recommended workflow for completing Week 08.

The intern should not wire every subsystem at once and debug the full prototype blindly.

The intern should first define the subsystems and interfaces, validate smaller pieces, then integrate the system in stages while documenting states and limitations.

Every major concept should follow this cycle:

```text
Define -> Validate -> Integrate -> Observe -> Test -> Document -> Explain
```

---

## 2. Weekly Learning Outcomes

By the end of Week 08, the intern should be able to:

1. Define at least two subsystems.
2. Explain the interfaces between those subsystems.
3. Create at least three system states.
4. Add startup diagnostics.
5. Integrate the parts in a deliberate order.
6. Run integration tests.
7. Document limitations and failure behavior.
8. Prepare the prototype as a capstone direction.

---

## 3. Phase-Based Weekly Flow

## Phase 1 - Concept and Subsystem Planning

**Recommended time:** 1-2 hours  
**Primary files:** `README.md`, `01_subsystems_interfaces_and_integration_planning.md`

### Goals

- Choose the prototype concept.
- Define the subsystems.

### Required actions

1. Read `README.md`.
2. Write the problem statement.
3. Create the subsystem table.

### Evidence to save

```text
README.md
docs/subsystem_table.md
```

---

## Phase 2 - States and Architecture

**Recommended time:** 2-3 hours  
**Primary files:** `02_system_states_startup_and_error_behavior.md`, `03_architecture_and_data_control_flow_documentation.md`

### Goals

- Define the system states.
- Explain the data and control flow.

### Required actions

1. Create the state table.
2. Create the interface table.
3. Create the architecture diagram.

### Evidence to save

```text
docs/state_table.md
docs/interface_table.md
diagrams/architecture_diagram.png
```

---

## Phase 3 - Incremental Integration

**Recommended time:** 3-5 hours  
**Primary files:** `04_incremental_integration_and_subsystem_validation.md`

### Goals

- Validate the parts before full integration.
- Add startup diagnostics.

### Required actions

1. Test each subsystem separately.
2. Integrate two parts first.
3. Capture startup diagnostics.

### Evidence to save

```text
code/integrated_smart_device_prototype/integrated_smart_device_prototype.ino
evidence/startup_diagnostics_capture.md
```

---

## Phase 4 - State Logic and Outputs

**Recommended time:** 2-4 hours  
**Primary files:** `05_alert_logic_outputs_and_state_transitions.md`

### Goals

- Connect inputs to outputs through named states.
- Demonstrate alert behavior.

### Required actions

1. Define alert and normal states.
2. Implement output behavior.
3. Update the state table if the logic changes.

### Evidence to save

```text
docs/state_table.md
test_logs/integration_test_log.md
```

---

## Phase 5 - Integration Testing and Limitations

**Recommended time:** 2-4 hours  
**Primary files:** `06_integration_testing_demo_evidence_and_limitations.md`, `07_troubleshooting_integration_failures_and_recovery_behavior.md`

### Goals

- Capture integration evidence.
- Document limitations and failures honestly.

### Required actions

1. Complete the integration test log.
2. Capture demo evidence.
3. Write known limitations.
4. Write troubleshooting notes.

### Evidence to save

```text
test_logs/integration_test_log.md
evidence/demo_capture.md
docs/known_limitations.md
docs/debugging_notes.md
```

---

## 4. Final Readiness Checkpoint

Before Week 08 is considered complete, the intern should be able to:

1. explain the subsystems and interfaces
2. show the state table and startup diagnostics
3. explain the integration order
4. point to demo evidence and integration tests
5. describe at least one known limitation honestly