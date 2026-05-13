# Week 06 - IoT, Networking & Remote Monitoring Dashboard

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 06  
**Theme:** Connected devices, IoT data flow, remote monitoring, and system visibility  
**Main Lab:** Remote Monitoring Dashboard  
**Audience:** Engineering interns preparing for embedded systems, IoT, controls, automation, robotics, or related technical internships  
**Delivery Standard:** Mentor-guided, beginner-friendly, evidence-driven, technically explainable, and internship-ready

---

## 1. Week Mission

This week teaches the intern how to move sensor data beyond the local serial monitor and into a connected or remotely visible system.

The intern will build a Remote Monitoring Dashboard that reads at least one sensor, displays the data outside the microcontroller, updates repeatedly, includes a device status field, documents the data flow, protects real credentials, and simulates one failure condition.

The visible result is practical: a device can publish or present sensor data outside the microcontroller environment.

The professional result is deeper: the intern learns to think about connected-system architecture, configuration safety, remote visibility, recovery behavior, and how another reviewer would reproduce the setup.

By the end of the week, the intern should be able to say:

> "I built a remote monitoring dashboard for an embedded device, documented the data flow from sensor to remote view, protected configuration details, reported device status, and tested at least one failure condition in the connected system."

---

## 2. Why This Week Matters Professionally

Modern embedded systems are often more valuable when their data can be seen remotely, logged elsewhere, or used in a connected workflow.

An intern who can explain local versus remote visibility, credential safety, update behavior, and failure recovery is already practicing the habits needed for real IoT and monitoring systems.

This week supports later work in:

- IoT systems
- industrial monitoring
- connected prototypes
- remote telemetry
- embedded dashboards
- system observability

---

## 3. Required Week Structure

The Week 06 work package is organized as a modular Markdown delivery.

```text
06 Week 06/
├── 00 readme first/
│   ├── PACKAGE_MANIFEST.md
│   ├── README.md
│   ├── week_06_learning_path.md
│   └── week_06_assignment.md
├── 01 sessions/
│   ├── 01_iot_architecture_local_vs_remote_monitoring.md
│   ├── 02_network_interfaces_http_mqtt_and_dashboard_options.md
│   ├── 03_wifi_setup_credential_safety_and_configuration.md
│   ├── 04_remote_data_flow_status_fields_and_refresh_behavior.md
│   ├── 05_dashboard_implementation_paths_and_readable_outputs.md
│   ├── 06_failure_simulation_recovery_and_system_visibility.md
│   └── 07_setup_instructions_security_notes_and_reviewability.md
├── 02 labs/
│   └── lab_01_remote_monitoring_dashboard.md
├── 03 templates/
│   ├── config_example_template.md
│   ├── dashboard_capture_template.md
│   ├── data_flow_diagram_template.md
│   ├── evidence_index_template.md
│   ├── git_command_log_template.md
│   ├── git_commit_history_template.md
│   ├── security_notes_template.md
│   ├── setup_instructions_template.md
│   ├── status_field_notes_template.md
│   ├── test_log_template.md
│   ├── troubleshooting_log_template.md
│   └── weekly_report_template.md
├── 04 rubrics/
│   └── week_06_rubric.md
└── 05 references/
    └── week_06_references.md
```

---

## 4. Required Sessions

Complete the sessions in order.

| Session | Title | Primary Outcome |
|---:|---|---|
| 01 | IoT Architecture, Local vs Remote Monitoring | Understand why remote visibility changes system value. |
| 02 | Network Interfaces, HTTP, MQTT, and Dashboard Options | Choose an approach intentionally. |
| 03 | Wi-Fi Setup, Credential Safety, and Configuration | Protect secrets and document configuration discipline. |
| 04 | Remote Data Flow, Status Fields, and Refresh Behavior | Make the connected behavior observable and explainable. |
| 05 | Dashboard Implementation Paths and Readable Outputs | Present the data clearly outside the microcontroller. |
| 06 | Failure Simulation, Recovery, and System Visibility | Test failure behavior honestly. |
| 07 | Setup Instructions, Security Notes, and Reviewability | Make the project reproducible for another reviewer. |

---

## 5. Required Lab

The required lab is:

```text
02 labs/lab_01_remote_monitoring_dashboard.md
```

The intern must build a Remote Monitoring Dashboard that satisfies the following:

1. Collects at least one sensor reading.
2. Displays the reading outside the microcontroller.
3. Updates repeatedly.
4. Includes a device status field.
5. Includes a data flow diagram.
6. Does not expose real credentials.
7. Documents how to run the dashboard.
8. Simulates and documents one failure.

---

## 6. Required Evidence

Required evidence files:

```text
README.md
code/remote_monitoring_dashboard/remote_monitoring_dashboard.ino
code/config_example.h
diagrams/data_flow_diagram.png
docs/setup_instructions.md
docs/security_notes.md
docs/status_field_notes.md
docs/debugging_notes.md
docs/git_commit_history.md
evidence/evidence_index.md
evidence/dashboard_capture.md
test_logs/test_log.md
weekly_report.md
```

Recommended supporting evidence:

```text
optional setup photo of the connected hardware
optional demo video showing refresh behavior
optional docs/git_command_log.md when Git is still new or setup problems appear
```

---

## 7. Required Repository Structure for Intern Work

```text
orion-engineering-labs/
└── week_06_iot_remote_monitoring/
    ├── README.md
    ├── code/
    │   ├── remote_monitoring_dashboard/
    │   │   └── remote_monitoring_dashboard.ino
    │   └── config_example.h
    ├── diagrams/
    │   └── data_flow_diagram.png
    ├── docs/
    │   ├── setup_instructions.md
    │   ├── security_notes.md
    │   ├── status_field_notes.md
    │   ├── debugging_notes.md
    │   └── git_commit_history.md
    ├── evidence/
    │   ├── evidence_index.md
    │   └── dashboard_capture.md
    ├── test_logs/
    │   └── test_log.md
    └── weekly_report.md
```

Optional Git onboarding support file:

```text
docs/git_command_log.md
```

---

## 8. Recommended Sequence

1. Read this README.
2. Follow `week_06_learning_path.md`.
3. Complete each session in order.
4. Create the repository structure before writing the network logic.
5. If Git is still new, use the Git command log template while setting up the repository.
6. Complete the lab.
7. Capture dashboard or remote output evidence.
8. Document setup and security notes.
9. Complete the weekly report.
10. Perform mentor or self-review using the rubric.

---

## 9. Estimated Time Commitment

Recommended time for Week 06:

| Phase | Estimated Time |
|---|---:|
| Architecture and interface planning | 1-2 hours |
| Configuration and connectivity setup | 2-4 hours |
| Sensor-to-dashboard implementation | 3-5 hours |
| Failure testing and capture | 2-3 hours |
| Documentation and review | 2-4 hours |

Total recommended time: **10-18 hours**.

---

## 10. Completion Criteria

Week 06 is complete only when:

1. At least one sensor reading appears outside the microcontroller.
2. The remote or connected view updates repeatedly.
3. A status field exists.
4. A data flow diagram exists.
5. Real credentials are not committed.
6. Setup instructions are reviewable.
7. One failure condition is documented.
8. The weekly report is complete.
9. The intern can explain the connected-system flow and its limits.

---

## 11. Closing Direction

This week turns a local embedded prototype into a connected system.

That means architecture, configuration discipline, and reviewer-facing setup instructions now matter as much as the code itself.