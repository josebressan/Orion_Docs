# Main Lab - Remote Monitoring Dashboard

## Lab objective

Build a connected system that reads at least one sensor, displays the result outside the microcontroller, reports status, protects configuration details, and documents one failure condition.

## System requirements

1. Collect at least one sensor reading.
2. Display the reading outside the microcontroller.
3. Update readings repeatedly.
4. Include at least one device status field.
5. Create a data flow diagram.
6. Avoid exposing real credentials.
7. Document how to run the dashboard.
8. Simulate and document one failure.
9. Include README, code, evidence, tests, and a weekly report.

## Required Repository Structure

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

## Step-by-Step Lab Procedure

## Step 1 - Prepare the repository and documentation files

Create the folder structure before writing the connection logic.

## Step 2 - Write the README and choose the connected path

Document the selected approach and data flow before implementation begins.

## Step 3 - Create the config example and security notes

Provide safe configuration scaffolding and explain how secrets stay private.

## Step 4 - Build the data flow and remote output

Read a sensor and make the value visible remotely.

## Step 5 - Add status fields and refresh behavior

Show system status clearly and document how often the remote view updates.

## Step 6 - Simulate a failure condition

Document what happens during one failure case.

## Step 7 - Complete required validation artifacts

Before the final push, complete the required validation artifacts in this order:

1. fill in the dashboard capture
2. fill in the test log
3. confirm the deliverable checklist

### Dashboard capture template

Create `evidence/dashboard_capture.md`.

```markdown
# Week 06 Dashboard Capture

## Test Conditions

- Board:
- Sensor:
- Communication path:
- Status fields:

## Capture Summary

- What does the remote view show?
- What proves the data updated more than once?
- What proves the system status is visible?
```

### Test case template

Create `test_logs/test_log.md`.

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Device starts and prints startup message | Startup behavior is visible | | | | |
| TC-02 | Network or interface connects | The selected connection path becomes active | | | | |
| TC-03 | Sensor reading appears | At least one live value is shown remotely | | | | |
| TC-04 | Dashboard or remote output displays data | Data is visible outside the microcontroller | | | | |
| TC-05 | Data refreshes repeatedly | Remote output updates more than once | | | | |
| TC-06 | Status field is visible | System status can be interpreted by the reviewer | | | | |
| TC-07 | Failure behavior is documented | One failure condition is captured honestly | | | | |
| TC-08 | Real credentials are not in GitHub | Public repository contains only safe configuration files | | | | |

### Deliverable checklist

Week 06 is complete only when the repository includes:

1. `README.md`
2. source code
3. config example
4. data flow diagram
5. setup instructions
6. security notes
7. status field notes
8. dashboard capture
9. test log
10. troubleshooting notes
11. evidence index
12. Git commit history
13. weekly report

## Lab Submission Rule

The lab is not complete until the intern has code, safe configuration scaffolding, remote output evidence, failure notes, structured test results, and a weekly report.

Connected output without configuration discipline is not internship-ready work.