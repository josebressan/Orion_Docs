# Week 08 - System Integration & Smart Device Prototype

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 08  
**Theme:** System integration, interfaces, requirements, and prototype reliability  
**Main Lab:** Integrated Smart Device Prototype  
**Audience:** Engineering interns preparing for embedded systems, IoT, robotics, automation, controls, or related technical internships  
**Delivery Standard:** Mentor-guided, beginner-friendly, evidence-driven, technically explainable, and internship-ready

---

## 1. Week Mission

This week teaches the intern how to combine previously separate skills into one integrated system.

The intern will build an Integrated Smart Device Prototype that includes at least two subsystems, reads at least one sensor, drives at least one output, defines at least three system states, includes startup diagnostics, and records integration tests and known limitations.

The visible result is practical: the project behaves like a coordinated system instead of unrelated parts.

The professional result is deeper: the intern learns how to define subsystem boundaries, integrate incrementally, test state behavior, and explain limitations honestly.

By the end of the week, the intern should be able to say:

> "I built an integrated smart device prototype that combined sensing, control logic, and output behavior into a system with documented interfaces, startup diagnostics, named states, integration tests, and known limitations."

---

## 2. Why This Week Matters Professionally

Engineers rarely deliver isolated pieces forever. They deliver systems.

An intern who can explain subsystem boundaries, startup behavior, integration order, and known limitations is much closer to real product and prototype work.

This week supports later work in:

- system integration
- embedded prototyping
- robotics
- smart-device design
- controls integration
- capstone planning

---

## 3. Required Week Structure

The Week 08 work package is organized as a modular Markdown delivery.

```text
08 Week 08/
├── 00 readme first/
│   ├── PACKAGE_MANIFEST.md
│   ├── README.md
│   ├── week_08_learning_path.md
│   └── week_08_assignment.md
├── 01 sessions/
│   ├── 01_subsystems_interfaces_and_integration_planning.md
│   ├── 02_system_states_startup_and_error_behavior.md
│   ├── 03_architecture_and_data_control_flow_documentation.md
│   ├── 04_incremental_integration_and_subsystem_validation.md
│   ├── 05_alert_logic_outputs_and_state_transitions.md
│   ├── 06_integration_testing_demo_evidence_and_limitations.md
│   └── 07_troubleshooting_integration_failures_and_recovery_behavior.md
├── 02 labs/
│   └── lab_01_integrated_smart_device_prototype.md
├── 03 templates/
│   ├── demo_capture_template.md
│   ├── evidence_index_template.md
│   ├── git_command_log_template.md
│   ├── git_commit_history_template.md
│   ├── integration_test_log_template.md
│   ├── interface_table_template.md
│   ├── known_limitations_template.md
│   ├── startup_diagnostics_capture_template.md
│   ├── state_table_template.md
│   ├── subsystem_table_template.md
│   ├── troubleshooting_log_template.md
│   └── weekly_report_template.md
├── 04 rubrics/
│   └── week_08_rubric.md
└── 05 references/
    └── week_08_references.md
```

---

## 4. Required Sessions

Complete the sessions in order.

| Session | Title | Primary Outcome |
|---:|---|---|
| 01 | Subsystems, Interfaces, and Integration Planning | Break the prototype into reviewable parts. |
| 02 | System States, Startup, and Error Behavior | Define how the full system behaves across conditions. |
| 03 | Architecture and Data-Control Flow Documentation | Explain how information and commands move through the prototype. |
| 04 | Incremental Integration and Subsystem Validation | Integrate parts in a deliberate order. |
| 05 | Alert Logic, Outputs, and State Transitions | Connect state behavior to visible actions. |
| 06 | Integration Testing, Demo Evidence, and Limitations | Validate the whole system and capture evidence. |
| 07 | Troubleshooting Integration Failures and Recovery Behavior | Diagnose failures that appear only when parts interact. |

---

## 5. Required Lab

The required lab is:

```text
02 labs/lab_01_integrated_smart_device_prototype.md
```

The intern must build an Integrated Smart Device Prototype that satisfies the following:

1. Includes at least two subsystems.
2. Reads at least one sensor.
3. Produces at least one output.
4. Includes at least three system states.
5. Includes startup diagnostics.
6. Includes alert or threshold behavior.
7. Runs integration tests.
8. Documents known limitations.

---

## 6. Required Evidence

Required evidence files:

```text
README.md
code/integrated_smart_device_prototype/integrated_smart_device_prototype.ino
diagrams/architecture_diagram.png
diagrams/wiring_diagram.png
docs/subsystem_table.md
docs/interface_table.md
docs/state_table.md
docs/known_limitations.md
docs/debugging_notes.md
docs/git_commit_history.md
evidence/evidence_index.md
evidence/startup_diagnostics_capture.md
evidence/demo_capture.md
test_logs/integration_test_log.md
weekly_report.md
```

Recommended supporting evidence:

```text
optional setup photo of the integrated prototype
optional docs/git_command_log.md when Git is still new or setup problems appear
```

---

## 7. Required Repository Structure for Intern Work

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

## 8. Recommended Sequence

1. Read this README.
2. Follow `week_08_learning_path.md`.
3. Complete each session in order.
4. Define the subsystems before writing the integrated logic.
5. Integrate incrementally, not all at once.
6. Capture startup diagnostics and demo evidence.
7. Document known limitations.
8. Complete the weekly report.

---

## 9. Estimated Time Commitment

Recommended time for Week 08:

| Phase | Estimated Time |
|---|---:|
| Prototype concept and subsystem planning | 1-2 hours |
| Wiring and subsystem validation | 2-4 hours |
| Integration and state logic | 3-6 hours |
| Integration testing and demo capture | 2-4 hours |
| Documentation and review | 2-4 hours |

Total recommended time: **10-20 hours**.

---

## 10. Completion Criteria

Week 08 is complete only when:

1. At least two subsystems are integrated.
2. At least one sensor and one output are active.
3. At least three system states are defined.
4. Startup diagnostics are captured.
5. Integration tests are recorded.
6. Alert or threshold behavior is demonstrated.
7. Known limitations are documented.
8. The weekly report is complete.
9. The intern can explain the system as a whole, not only as separate parts.

---

## 11. Closing Direction

This week turns individual technical skills into a coherent system.

That is where integration discipline, state design, and honest limitation notes become essential.