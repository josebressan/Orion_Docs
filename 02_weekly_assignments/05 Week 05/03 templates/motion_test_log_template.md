# Motion Test Log Template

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