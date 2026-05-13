# Test Log Template

Create `test_logs/test_log.md`.

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Sensor 1 initializes and reads | Reading appears with label and units | | | | |
| TC-02 | Sensor 2 initializes and reads | Reading appears with label and units | | | | |
| TC-03 | Output columns are labeled | Output is readable without guessing | | | | |
| TC-04 | Sampling interval is predictable | Readings update near the planned interval | | | | |
| TC-05 | Classification changes at threshold | Named state changes when expected | | | | |
| TC-06 | Alert appears when threshold is triggered | Alert condition becomes visible | | | | |
| TC-07 | At least 50 samples are saved | Sample file contains the required data | | | | |
| TC-08 | Noise or limitations are documented | Data-quality note explains the observation | | | | |