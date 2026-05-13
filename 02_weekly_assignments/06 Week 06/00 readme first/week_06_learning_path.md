# Week 06 Learning Path - IoT, Networking & Remote Monitoring Dashboard

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 06  
**Main Lab:** Remote Monitoring Dashboard  
**Purpose:** Guide the intern through connected-system planning, credential-safe configuration, remote data display, failure testing, and evidence-driven reporting.

---

## 1. How to Use This Learning Path

This learning path is the recommended workflow for completing Week 06.

The intern should not begin by pasting Wi-Fi credentials into code and hoping a dashboard appears.

The intern should first choose the connected-system approach, document the data flow, create a safe configuration path, and then add remote display, status reporting, and failure testing.

Every major concept should follow this cycle:

```text
Understand -> Choose -> Configure -> Connect -> Display -> Test -> Document -> Explain
```

---

## 2. Weekly Learning Outcomes

By the end of Week 06, the intern should be able to:

1. Explain basic IoT architecture.
2. Connect a device to a network or host interface safely.
3. Display sensor data outside the microcontroller.
4. Create a data flow diagram.
5. Implement device status fields.
6. Avoid publishing real credentials.
7. Document setup instructions another person can follow.
8. Simulate one failure condition.

---

## 3. Phase-Based Weekly Flow

## Phase 1 - Architecture and Interface Choice

**Recommended time:** 1-2 hours  
**Primary files:** `README.md`, `01_iot_architecture_local_vs_remote_monitoring.md`, `02_network_interfaces_http_mqtt_and_dashboard_options.md`

### Goals

- Choose the connected-system path.
- Understand how data will move from sensor to remote view.

### Required actions

1. Read `README.md`.
2. Choose web server, MQTT, or host-assisted dashboard path.
3. Start the data flow diagram notes.

### Evidence to save

```text
README.md
diagrams/data_flow_diagram.png
```

---

## Phase 2 - Configuration and Credential Safety

**Recommended time:** 1-2 hours  
**Primary files:** `03_wifi_setup_credential_safety_and_configuration.md`

### Goals

- Create a safe configuration workflow.
- Protect secrets.

### Required actions

1. Create `code/config_example.h`.
2. Write `docs/security_notes.md`.
3. Explain how real credentials are excluded.

### Evidence to save

```text
code/config_example.h
docs/security_notes.md
```

---

## Phase 3 - Connection and Status Visibility

**Recommended time:** 2-4 hours  
**Primary files:** `04_remote_data_flow_status_fields_and_refresh_behavior.md`

### Goals

- Connect the system.
- Add status fields.

### Required actions

1. Establish the selected connection path.
2. Add at least one status field.
3. Capture startup and runtime diagnostics.

### Evidence to save

```text
docs/status_field_notes.md
evidence/dashboard_capture.md
```

---

## Phase 4 - Remote Data Display

**Recommended time:** 2-4 hours  
**Primary files:** `05_dashboard_implementation_paths_and_readable_outputs.md`

### Goals

- Display data remotely.
- Make the output readable.

### Required actions

1. Display at least one sensor reading outside the microcontroller.
2. Capture the remote view.
3. Document refresh behavior.

### Evidence to save

```text
evidence/dashboard_capture.md
test_logs/test_log.md
```

---

## Phase 5 - Failure Simulation and Recovery Notes

**Recommended time:** 2-3 hours  
**Primary files:** `06_failure_simulation_recovery_and_system_visibility.md`

### Goals

- Test one failure condition.
- Explain what the system does under failure.

### Required actions

1. Simulate a failure such as sensor disconnect or network interruption.
2. Record the observed behavior.
3. Write `docs/debugging_notes.md`.

### Evidence to save

```text
docs/debugging_notes.md
test_logs/test_log.md
```

---

## Phase 6 - Setup Documentation and Review

**Recommended time:** 2-3 hours  
**Primary files:** `07_setup_instructions_security_notes_and_reviewability.md`

### Goals

- Make the project reproducible.
- Finish the weekly report.

### Required actions

1. Write `docs/setup_instructions.md`.
2. Update the evidence index.
3. Complete the weekly report.

### Evidence to save

```text
docs/setup_instructions.md
evidence/evidence_index.md
weekly_report.md
```

---

## 4. Final Readiness Checkpoint

Before Week 06 is considered complete, the intern should be able to:

1. explain the chosen communication approach
2. show the data flow diagram
3. explain how credentials were protected
4. show the remote output and status field
5. explain one failure condition and what the system did