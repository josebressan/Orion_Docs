# Week 04 Assignment - Sensors, Data Acquisition & Measurement Quality

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 04  
**Assignment:** Build, validate, document, and explain an Environmental Data Acquisition Station  
**Main Lab:** Environmental Data Acquisition Station  
**Required Output:** A complete, reviewable GitHub repository with source code, measurement documentation, sample data, evidence, troubleshooting notes, test logs, and a weekly report

---

## 1. Assignment Purpose

This assignment teaches the intern how to collect sensor measurements as engineering evidence instead of only generating raw output.

The goal is not only to print sensor values.

The goal is to practice a complete workflow:

```text
Select -> Plan -> Measure -> Capture -> Interpret -> Test -> Troubleshoot -> Document -> Explain
```

A sensor reading that appears once is a starting point.

A sensor system that reads multiple inputs, logs labeled samples, classifies one measurement, triggers an alert, and documents data quality is internship-ready engineering practice.

---

## 2. Career-Relevance Purpose

In a real internship, an engineer may ask:

- What does each sensor measure?
- What units are reported?
- How often is data collected?
- Why do you trust these readings?
- Did you observe noise or instability?
- What evidence proves the results?

This assignment gives the intern practice answering those questions with code, measurement tables, CSV-style data, logs, tests, and explanation instead of generic statements.

---

## 3. Learning Objectives

By completing this assignment, the intern will be able to:

1. Read at least two sensors.
2. Print labeled readings with units.
3. Collect at least 50 samples.
4. Save readings in a CSV-style file.
5. Classify at least one reading into a named state.
6. Implement at least one alert condition.
7. Evaluate data quality and limitations.
8. Document measurement evidence and technical observations.

---

## 4. Required Materials and Tools

| Material or Tool | Required? | Purpose |
|---|---:|---|
| Microcontroller board | Yes | Runs the data acquisition station. |
| Breadboard | Yes | Supports sensor wiring. |
| Jumper wires | Yes | Connects the board and the sensors. |
| DHT11 or DHT22 sensor | Recommended | Provides temperature or humidity measurement. |
| Ultrasonic distance sensor or analog light sensor | Recommended | Provides the second measurement channel. |
| LED and resistor | Recommended | Provides simple alert indication. |
| Arduino IDE or PlatformIO | Yes | Uploads and runs the firmware. |
| VS Code | Recommended | Edits code and documentation. |
| Git | Yes | Tracks engineering progress. |
| GitHub | Yes | Hosts the reviewable project package. |
| Spreadsheet software | Recommended | Helps review the sample data file. |

---

## 5. Required Concepts

The intern must complete or review these sessions before final submission:

1. Sensors, measurements, and units.
2. Sampling intervals, time-series thinking, and data capture.
3. Sensor interfaces, pinouts, and measurement tables.
4. Multi-sensor reading, labeled output, and units.
5. CSV logging, evidence capture, and sample discipline.
6. Classification, alert logic, and calibration thinking.
7. Noise, repeatability, and data-quality limitations.

---

## 6. Main Project: Environmental Data Acquisition Station

Build a microcontroller-based Environmental Data Acquisition Station.

The system must read at least two sensor measurements, print labeled rows with units, save at least 50 samples in a CSV-style format, classify one reading into a named state, and trigger at least one alert condition.

### Functional requirements

| Requirement ID | Requirement |
|---|---|
| R-01 | The system must read at least two sensor values. |
| R-02 | The output must show a sample number or timestamp. |
| R-03 | The system must collect at least 50 samples. |
| R-04 | At least one measurement must be classified into a named state. |
| R-05 | At least one alert condition must be implemented. |
| R-06 | Readings must be labeled clearly with units where appropriate. |
| R-07 | The sampling interval and assumptions must be documented. |
| R-08 | A CSV-style data file must be saved or copied. |
| R-09 | Data-quality notes must discuss stability, noise, or limitations. |
| R-10 | The repository must contain measurement evidence. |
| R-11 | At least one troubleshooting record must be documented. |
| R-12 | The repository must contain a weekly report. |
| R-13 | The Git commit history must show meaningful checkpoints across planning, implementation, data capture, and validation. |

---

## 7. Required Folder Structure

Create this structure in GitHub:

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

---

## 8. Required Session Set

Use these session files as the concept foundation for the lab:

| Session | File | Primary use in this assignment |
|---:|---|---|
| 01 | `01_sensors_measurements_and_units.md` | Understand what each sensor output means physically. |
| 02 | `02_sampling_intervals_time_series_and_data_capture.md` | Choose and justify the sampling rhythm. |
| 03 | `03_sensor_interfaces_pinouts_and_measurement_tables.md` | Document the sensor setup before collecting data. |
| 04 | `04_multi_sensor_reading_labeled_output_and_units.md` | Build readable labeled output for both sensors. |
| 05 | `05_csv_logging_evidence_capture_and_sample_discipline.md` | Save repeated readings in a reviewable format. |
| 06 | `06_classification_alert_logic_and_calibration_thinking.md` | Interpret measurements and create alert behavior. |
| 07 | `07_noise_repeatability_and_data_quality_limitations.md` | Evaluate the usefulness and limits of the readings. |

---

## 9. Step-by-Step Assignment Procedure

## Step 1 - Prepare the repository

Create the folder structure before wiring and coding.

### Evidence to save

```text
README.md
docs/git_commit_history.md
evidence/evidence_index.md
```

If Git is still new, use `03 templates/git_command_log_template.md` to create `docs/git_command_log.md` as optional support documentation while setting up and pushing the repository.

---

## Step 2 - Write the starting README and select the sensors

Before deep wiring or coding begins, create `README.md` so a reviewer can see the selected sensors, units, signal plan, and evidence path from the start.

Include:

1. project title
2. week objective
3. board used
4. selected sensors
5. measurement units
6. initial sampling plan
7. planned evidence files
8. completion status

### Evidence to save

```text
README.md
docs/sensor_table.md
```

---

## Step 3 - Create the sensor table and measurement notes

Document each sensor's measurement, interface, units, range, and notes.

### Evidence to save

```text
docs/sensor_table.md
```

---

## Step 4 - Document the sampling interval and measurement assumptions

Choose a predictable sampling interval and explain why it fits the project.

### Evidence to save

```text
docs/sampling_plan.md
```

---

## Step 5 - Wire the sensors and verify the connections

Wire at least two sensors and capture the wiring diagram and setup photo.

### Evidence to save

```text
diagrams/wiring_diagram.png
evidence/setup_photo.jpg
```

---

## Step 6 - Write code that reads both sensors and prints labeled rows

The output must show clear labels and units.

### Evidence to save

```text
code/environmental_data_acquisition_station/environmental_data_acquisition_station.ino
evidence/serial_output_capture.md
```

---

## Step 7 - Collect at least 50 samples and preserve the readings

Save the readings into a CSV-style file.

### Evidence to save

```text
evidence/sample_readings.csv
evidence/serial_output_capture.md
```

---

## Step 8 - Add classification logic and alert logic

Choose one measurement to classify into states such as COOL, NORMAL, or WARM and add one alert condition.

### Evidence to save

```text
code/environmental_data_acquisition_station/environmental_data_acquisition_station.ino
test_logs/test_log.md
```

---

## Step 9 - Evaluate data quality

Write notes about stability, noise, jumps, missing readings, environmental influences, or measurement limits.

### Evidence to save

```text
docs/data_quality_notes.md
```

---

## Step 10 - Run the required test cases

Use the test log template and capture results honestly.

### Evidence to save

```text
test_logs/test_log.md
```

---

## Step 11 - Document troubleshooting

Record at least one real troubleshooting case, even if the issue is small.

### Evidence to save

```text
docs/debugging_notes.md
```

---

## Step 12 - Complete the weekly report

Explain not only what the sensors reported, but how the data was collected and how trustworthy the measurements appear.

### Evidence to save

```text
weekly_report.md
```

---

## 10. Required Test Cases

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Sensor 1 initializes and reads | Reading appears with label and units |  |  |  |  |
| TC-02 | Sensor 2 initializes and reads | Reading appears with label and units |  |  |  |  |
| TC-03 | Serial output columns are labeled | Output is readable without guessing |  |  |  |  |
| TC-04 | Sampling interval is predictable | Readings update near the planned interval |  |  |  |  |
| TC-05 | Classification changes at threshold | Named state changes when expected |  |  |  |  |
| TC-06 | Alert appears when threshold is triggered | Alert condition becomes visible |  |  |  |  |
| TC-07 | At least 50 samples are saved | CSV-style file contains the required data |  |  |  |  |
| TC-08 | Noise or limitations are documented | Data-quality note explains the observation |  |  |  |  |

---

## 11. Required Validation

Before the week is considered complete, confirm all of the following:

1. Two sensor values are collected.
2. Output rows are labeled clearly.
3. At least 50 samples exist in a CSV-style file.
4. One measurement is classified into a named state.
5. At least one alert condition exists.
6. The sampling interval is documented.
7. Data-quality notes explain noise, repeatability, or limitations.
8. The Git commit history shows meaningful progress from planning through validation.

---

## 12. Required Evidence

Required proof files:

1. `README.md`
2. `code/environmental_data_acquisition_station/environmental_data_acquisition_station.ino`
3. `diagrams/wiring_diagram.png`
4. `docs/sensor_table.md`
5. `docs/sampling_plan.md`
6. `docs/data_quality_notes.md`
7. `docs/debugging_notes.md`
8. `docs/git_commit_history.md`
9. `evidence/evidence_index.md`
10. `evidence/setup_photo.jpg`
11. `evidence/serial_output_capture.md`
12. `evidence/sample_readings.csv`
13. `test_logs/test_log.md`
14. `weekly_report.md`

---

## 13. Required Deliverables

1. Week 04 README.
2. Source code.
3. Sensor wiring diagram.
4. Sensor table.
5. Sampling plan.
6. Data file with at least 50 samples.
7. Data-quality notes.
8. Photos or screenshots.
9. Test log.
10. Troubleshooting notes.
11. Weekly report.
12. Git commit history.

---

## 14. Weekly Report Requirements

Create `weekly_report.md` with these sections:

1. Summary.
2. Technical concepts practiced.
3. Requirements.
4. Design description.
5. Sampling and measurement approach.
6. Build evidence.
7. Test results.
8. Troubleshooting.
9. Data-quality observations.
10. Lessons learned.
11. Career connection.
12. Next week preparation.

---

## 15. Mentor Review Questions

1. What sensors did you use and why?
2. What units are reported?
3. How often is data collected?
4. What evidence shows the readings are reasonable?
5. Did you observe noise or instability?
6. What limitation matters most?
7. How would a professional validate accuracy further?

---

## 16. Intern Reflection Prompt

Write 150-250 words answering:

> This week I became a stronger engineering intern because...

The response must include specific technical details from this week. Avoid generic statements like "I learned a lot" or "it was interesting."

---

## 17. Stretch Challenges

Complete one stretch challenge if the core assignment is complete:

### Option 1

Add a moving average filter.

### Option 2

Display the readings on an OLED or LCD.

### Option 3

Create a chart showing one reading over time.

---

## 18. Interview Talking Point

> During Week 04, I built a data acquisition station that read multiple sensors, saved repeated measurements in a CSV-style format, classified a reading into a state, triggered an alert, and documented data quality observations such as noise and limitations.

---

## 19. Completion Criteria

Week 04 is complete only when:

- the main project works or the failure is honestly and clearly documented
- required evidence is saved in the repository
- test cases are completed or exceptions are explained
- troubleshooting notes are included
- the weekly report is complete
- the mentor review has been performed or simulated with honest self-review
- the intern can explain the work without reading directly from notes

---

## 20. Definition of Done

Week 04 is done when a reviewer can open the repository and understand:

1. what sensors were used
2. what they measured
3. how often the data was captured
4. what alert or classification logic existed
5. what sample data was saved
6. what the measurements suggested
7. what limitations remained
8. what the intern learned
9. how the work connects to engineering measurement practice