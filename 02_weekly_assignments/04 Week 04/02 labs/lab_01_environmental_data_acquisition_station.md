# Main Lab - Environmental Data Acquisition Station

## Lab objective

Build a microcontroller-based data acquisition station that reads at least two sensors, prints labeled measurements with units, records at least 50 samples, classifies one measurement into a named state, and triggers at least one alert condition.

## System requirements

1. Read at least two sensors.
2. Print sample number or timestamp.
3. Print labeled values with units.
4. Collect at least 50 samples.
5. Classify one reading into a named state.
6. Trigger at least one alert.
7. Save or copy readings to a CSV-style file.
8. Document the sampling interval and assumptions.
9. Write data-quality notes.
10. Include README, code, diagrams, evidence, tests, and a weekly report.

## Required Repository Structure

```text
orion-engineering-labs/
└── week_04_data_acquisition/
    ├── README.md
    ├── code/
    │   └── environmental_data_acquisition_station/
    │       └── environmental_data_acquisition_station.ino
    ├── diagrams/
    │   └── wiring_diagram.png
    ├── docs/
    │   ├── sensor_table.md
    │   ├── sampling_plan.md
    │   ├── data_quality_notes.md
    │   ├── debugging_notes.md
    │   └── git_commit_history.md
    ├── evidence/
    │   ├── evidence_index.md
    │   ├── setup_photo.jpg
    │   ├── serial_output_capture.md
    │   └── sample_readings.csv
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

Create the folder structure before wiring the sensors.

## Step 2 - Write the README and record the measurement plan

Before deep wiring or coding begins, create `README.md` so a reviewer can see the selected sensors, units, sampling plan, and evidence path.

Include:

- project name
- week objective
- board used
- selected sensors
- measurement units
- initial sampling interval
- planned evidence files
- completion status

## Step 3 - Create the sensor table and sampling plan

Document each sensor and the planned measurement rhythm.

## Step 4 - Wire both sensors and capture the setup

Create a wiring diagram and setup photo.

## Step 5 - Build labeled multi-sensor output

Read both sensors and print values with labels and units.

## Step 6 - Capture at least 50 samples

Use a repeatable interval and save the readings in `sample_readings.csv`.

## Step 7 - Add classification and alert logic

Pick one measurement to classify and add one alert condition.

## Step 8 - Review the sample data and write data-quality notes

Discuss stability, noise, jumps, missing values, or limitations.

## Step 9 - Complete required validation artifacts

Before the final push, complete the required validation artifacts in this order:

1. fill in the serial output capture
2. fill in the sample file
3. fill in the test log
4. confirm the deliverable checklist

### Serial output capture template

Create `evidence/serial_output_capture.md`.

```markdown
# Week 04 Serial Output Capture

## Test Conditions

- Board:
- Sensor 1:
- Sensor 2:
- Sampling interval:
- Classification logic:
- Alert logic:

## Output Sample

```text
Paste several sample lines here.
```

## Interpretation Notes

- Which lines prove both sensors are being read?
- Which lines prove the classification logic works?
- Which lines prove the alert condition works?
```

### Test case template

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

### Deliverable checklist

Week 04 is complete only when the repository includes:

1. `README.md`
2. source code
3. wiring diagram
4. sensor table
5. sampling plan
6. sample data file
7. data-quality notes
8. setup photo
9. serial output capture
10. test log
11. troubleshooting notes
12. evidence index
13. Git commit history
14. weekly report

## Lab Submission Rule

The lab is not complete until the intern has code, measurement documentation, sample data, data-quality observations, troubleshooting notes, structured test results, and a weekly report.

Sensor output without preserved measurement evidence is not internship-ready work.