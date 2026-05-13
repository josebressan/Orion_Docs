# Week 06 Assignment - IoT, Networking & Remote Monitoring Dashboard

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 06  
**Assignment:** Build, validate, document, and explain a Remote Monitoring Dashboard  
**Main Lab:** Remote Monitoring Dashboard  
**Required Output:** A complete, reviewable GitHub repository with source code, configuration guidance, remote output evidence, troubleshooting notes, test logs, and a weekly report

---

## 1. Assignment Purpose

This assignment teaches the intern how to turn a local embedded measurement into a connected system with remote visibility.

The goal is not only to show a sensor value in a browser or client.

The goal is to practice a complete workflow:

```text
Choose -> Configure -> Connect -> Display -> Test -> Troubleshoot -> Document -> Explain
```

A dashboard that appears once is a starting point.

A connected system that documents data flow, protects credentials, reports status, and explains failure behavior is internship-ready engineering practice.

---

## 2. Career-Relevance Purpose

In a real internship, an engineer may ask:

- What communication approach did you choose?
- How does the data move through the system?
- How is remote monitoring different from local serial output?
- How did you protect credentials?
- What failure condition did you test?
- What evidence proves the dashboard works?

This assignment gives the intern practice answering those questions with code, diagrams, security notes, logs, tests, and explanation instead of generic statements.

---

## 3. Learning Objectives

By completing this assignment, the intern will be able to:

1. Explain basic IoT architecture.
2. Connect a device to a network or host interface.
3. Display sensor data outside the microcontroller.
4. Create a data flow diagram.
5. Implement device status such as CONNECTED or SENSOR_FAIL.
6. Protect or exclude real credentials from GitHub.
7. Document setup instructions.
8. Simulate one failure condition.

---

## 4. Required Materials and Tools

| Material or Tool | Required? | Purpose |
|---|---:|---|
| ESP32 or connectivity-capable board | Recommended | Supports network-connected behavior. |
| Sensor from Week 04 | Recommended | Provides live measurement data. |
| Breadboard and jumper wires | Yes | Supports the connected hardware setup. |
| Wi-Fi network or selected host interface | Yes | Provides the communication path. |
| Browser, MQTT client, or host dashboard | Yes | Shows the remote data. |
| Git and GitHub | Yes | Track project history and protect configuration discipline. |

---

## 5. Required Concepts

The intern must complete or review these sessions before final submission:

1. IoT architecture and local versus remote monitoring.
2. Network interfaces, HTTP, MQTT, and dashboard options.
3. Wi-Fi setup, credential safety, and configuration.
4. Remote data flow, status fields, and refresh behavior.
5. Dashboard implementation paths and readable outputs.
6. Failure simulation, recovery, and system visibility.
7. Setup instructions, security notes, and reviewability.

---

## 6. Main Project: Remote Monitoring Dashboard

Build a Remote Monitoring Dashboard.

The system must collect at least one sensor reading, display it outside the microcontroller, update repeatedly, include a status field, document the data flow, and simulate one failure condition.

### Functional requirements

| Requirement ID | Requirement |
|---|---|
| R-01 | The system must collect at least one sensor reading. |
| R-02 | The reading must be displayed outside the microcontroller. |
| R-03 | The remote output must update repeatedly. |
| R-04 | The system must include a visible status field. |
| R-05 | The project must include a data flow diagram. |
| R-06 | Real credentials must not be exposed in GitHub. |
| R-07 | Setup instructions must be documented clearly. |
| R-08 | One failure condition must be simulated and documented. |
| R-09 | The repository must contain remote output evidence. |
| R-10 | At least one troubleshooting record must be documented. |
| R-11 | The repository must contain a weekly report. |
| R-12 | The Git commit history must show meaningful checkpoints across planning, configuration, implementation, and validation. |

---

## 7. Required Folder Structure

Create this structure in GitHub:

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

## 8. Required Session Set

| Session | File | Primary use in this assignment |
|---:|---|---|
| 01 | `01_iot_architecture_local_vs_remote_monitoring.md` | Understand how the system creates remote visibility. |
| 02 | `02_network_interfaces_http_mqtt_and_dashboard_options.md` | Choose an interface path intentionally. |
| 03 | `03_wifi_setup_credential_safety_and_configuration.md` | Configure the system without exposing secrets. |
| 04 | `04_remote_data_flow_status_fields_and_refresh_behavior.md` | Make the connected behavior visible and understandable. |
| 05 | `05_dashboard_implementation_paths_and_readable_outputs.md` | Present data clearly outside the board. |
| 06 | `06_failure_simulation_recovery_and_system_visibility.md` | Test how the system behaves when something fails. |
| 07 | `07_setup_instructions_security_notes_and_reviewability.md` | Make the project reproducible for another reviewer. |

---

## 9. Step-by-Step Assignment Procedure

## Step 1 - Prepare the repository

Create the folder structure before writing the connected-system logic.

### Evidence to save

```text
README.md
docs/git_commit_history.md
evidence/evidence_index.md
```

If Git is still new, use `03 templates/git_command_log_template.md` to create `docs/git_command_log.md` as optional support documentation while setting up and pushing the repository.

---

## Step 2 - Write the starting README and choose the communication path

Before deep coding begins, create `README.md` so a reviewer can see the chosen interface path, sensor source, data flow, and evidence plan.

Include:

1. project title
2. week objective
3. board used
4. selected communication approach
5. selected sensor source
6. initial status fields
7. planned evidence files
8. completion status

### Evidence to save

```text
README.md
diagrams/data_flow_diagram.png
```

---

## Step 3 - Create the configuration and credential-safety path

Create `config_example.h` and document how real credentials are excluded.

### Evidence to save

```text
code/config_example.h
docs/security_notes.md
```

---

## Step 4 - Build the connection and remote output path

Connect the device and make at least one sensor reading visible remotely.

### Evidence to save

```text
code/remote_monitoring_dashboard/remote_monitoring_dashboard.ino
evidence/dashboard_capture.md
```

---

## Step 5 - Add status fields and refresh behavior

Document what the status field means and how often the remote output updates.

### Evidence to save

```text
docs/status_field_notes.md
test_logs/test_log.md
```

---

## Step 6 - Simulate a failure condition

Document what happens during a sensor disconnect, Wi-Fi issue, or similar connected-system fault.

### Evidence to save

```text
docs/debugging_notes.md
test_logs/test_log.md
```

---

## Step 7 - Write setup instructions and finish the weekly report

Document how another reviewer would run the system.

### Evidence to save

```text
docs/setup_instructions.md
weekly_report.md
```

---

## 10. Required Test Cases

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Device starts and prints startup message | Startup behavior is visible |  |  |  |  |
| TC-02 | Network or interface connects | The selected connection path becomes active |  |  |  |  |
| TC-03 | Sensor reading appears | At least one live value is shown remotely |  |  |  |  |
| TC-04 | Dashboard or remote output displays data | Data is visible outside the microcontroller |  |  |  |  |
| TC-05 | Data refreshes repeatedly | Remote output updates more than once |  |  |  |  |
| TC-06 | Status field is visible | System status can be interpreted by the reviewer |  |  |  |  |
| TC-07 | Failure behavior is documented | One failure condition is captured honestly |  |  |  |  |
| TC-08 | Real credentials are not in GitHub | Public repository contains only safe configuration files |  |  |  |  |

---

## 11. Required Validation

Before the week is considered complete, confirm all of the following:

1. At least one sensor reading appears outside the microcontroller.
2. The connected output updates repeatedly.
3. A status field is visible and documented.
4. A data flow diagram exists.
5. Real credentials are not exposed.
6. Setup instructions are reviewable.
7. One failure condition is documented.
8. The Git commit history shows meaningful progress from planning through validation.

---

## 12. Required Evidence

Required proof files:

1. `README.md`
2. `code/remote_monitoring_dashboard/remote_monitoring_dashboard.ino`
3. `code/config_example.h`
4. `diagrams/data_flow_diagram.png`
5. `docs/setup_instructions.md`
6. `docs/security_notes.md`
7. `docs/status_field_notes.md`
8. `docs/debugging_notes.md`
9. `docs/git_commit_history.md`
10. `evidence/evidence_index.md`
11. `evidence/dashboard_capture.md`
12. `test_logs/test_log.md`
13. `weekly_report.md`

---

## 13. Required Deliverables

1. Week 06 README.
2. Source code.
3. Config example file.
4. Data flow diagram.
5. Setup instructions.
6. Security notes.
7. Dashboard or remote output capture.
8. Test log.
9. Troubleshooting notes.
10. Weekly report.
11. Git commit history.

---

## 14. Weekly Report Requirements

Create `weekly_report.md` with these sections:

1. Summary.
2. Technical concepts practiced.
3. Requirements.
4. Design description.
5. Data flow and configuration approach.
6. Build evidence.
7. Test results.
8. Troubleshooting.
9. Security and limitation notes.
10. Lessons learned.
11. Career connection.
12. Next week preparation.

---

## 15. Mentor Review Questions

1. What communication approach did you choose?
2. What is the data flow?
3. How is remote monitoring different from the Serial Monitor?
4. How did you protect credentials?
5. What failure did you simulate?
6. What limitation matters most?
7. How could this system be used in a real application?

---

## 16. Intern Reflection Prompt

Write 150-250 words answering:

> This week I became a stronger engineering intern because...

The response must include specific technical details from this week. Avoid generic statements like "I learned a lot" or "it was interesting."

---

## 17. Stretch Challenges

Complete one stretch challenge if the core assignment is complete:

### Option 1

Improve dashboard readability.

### Option 2

Publish multiple MQTT topics.

### Option 3

Add alert notification when a threshold is exceeded.

---

## 18. Interview Talking Point

> During Week 06, I built a remote monitoring dashboard for an embedded sensor device, displayed sensor data outside the microcontroller, documented data flow, protected credentials, and tested failure behavior.

---

## 19. Completion Criteria

Week 06 is complete only when:

- the main project works or the failure is honestly and clearly documented
- required evidence is saved in the repository
- test cases are completed or exceptions are explained
- troubleshooting notes are included
- the weekly report is complete
- the mentor review has been performed or simulated with honest self-review
- the intern can explain the work without reading directly from notes

---

## 20. Definition of Done

Week 06 is done when a reviewer can open the repository and understand:

1. how the device connects to the remote view
2. what data is shown
3. what status fields exist
4. how the system is configured safely
5. what failure behavior was tested
6. what worked
7. what limitations remained
8. what the intern learned
9. how the work connects to connected embedded systems