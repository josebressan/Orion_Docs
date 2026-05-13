# Test Plan Template

## Purpose

Use the test plan when a project has enough complexity that informal testing is no longer sufficient.

This template helps the intern move from “I tried it” to “I verified it against specific requirements.”

## Expected Scale

Typical ORION use:

- simple early-week lab: 5 to 8 meaningful test cases
- multi-sensor or integrated system: 8 to 15 meaningful test cases
- capstone: 10 or more cases including edge conditions and failure behavior

## Project name

## Test objective

What are you trying to verify?

## System under test

Describe the hardware, firmware, software, or integrated system being tested.

## Requirements being tested

| Requirement ID | Requirement | Test method |
|---|---|---|
|  |  |  |

## Test environment

- Hardware setup:
- Software version:
- Power source:
- Sensor conditions:
- Other assumptions:

## Test case guidance

Include a balanced set of cases such as:

- normal operation
- boundary or threshold behavior
- fault or disconnect behavior
- documentation consistency checks

## Test cases

| Test ID | Description | Steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| T-001 |  |  |  |  |  |
| T-002 |  |  |  |  |  |
| T-003 |  |  |  |  |  |

## Failure log

| Failure | Possible cause | Investigation | Resolution |
|---|---|---|---|
|  |  |  |  |

## Test conclusion

Summarize whether the system meets requirements.

## Remaining risks

List what still needs improvement or further validation.

## Filled Example — Week 4 Environmental Monitor

| Test ID | Description | Steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| T-001 | Sensor powers and initializes | Power board and run startup code | Sensor values appear within 10 seconds | Sensor values appeared after 6 seconds | Pass |
| T-002 | Threshold alert triggers | Warm sensor reading above threshold | Alert LED turns on | Alert LED turned on at expected threshold | Pass |
| T-003 | Missing sensor is handled | Disconnect sensor and run code | System reports failure or safe fallback | Serial output reported read failure | Pass |
