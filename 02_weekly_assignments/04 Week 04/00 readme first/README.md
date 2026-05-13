# Week 04 - Sensors, Data Acquisition & Measurement Quality

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 04  
**Theme:** Sensors, data acquisition, calibration thinking, and measurement quality  
**Main Lab:** Environmental Data Acquisition Station  
**Audience:** Engineering interns preparing for embedded systems, controls, robotics, automation, mechatronics, test engineering, or related technical internships  
**Delivery Standard:** Mentor-guided, beginner-friendly, evidence-driven, technically explainable, and internship-ready

---

## 1. Week Mission

This week teaches the intern how to collect sensor data in a way that is useful for engineering work instead of only printing numbers.

The intern will build an Environmental Data Acquisition Station that reads at least two sensors, prints labeled values with units, records at least 50 samples, classifies one reading, triggers at least one alert condition, and documents the quality of the collected data.

The visible result is practical: a microcontroller-based system reads and reports measurements repeatedly.

The professional result is deeper: the intern learns how to think about sampling interval, repeatability, noise, missing values, threshold logic, and measurement limitations.

By the end of the week, the intern should be able to say:

> "I built a data acquisition station that read multiple sensors, logged labeled readings, saved sample data in a CSV-style format, classified one measurement into a state, triggered an alert condition, and documented data quality observations such as noise, repeatability, and limitations."

---

## 2. Why This Week Matters Professionally

Engineering teams do not only collect data. They evaluate whether the data is useful.

An intern who can show sampling discipline, clear measurement notes, threshold logic, and honest commentary about noise or limitations is already working at a stronger professional level than someone who only pastes raw serial output into a report.

This week supports later work in:

- test engineering
- controls and instrumentation
- environmental sensing
- robotics telemetry
- manufacturing diagnostics
- IoT monitoring systems

---

## 3. Required Week Structure

The Week 04 work package is organized as a modular Markdown delivery.

```text
04 Week 04/
├── 00 readme first/
│   ├── PACKAGE_MANIFEST.md
│   ├── README.md
│   ├── week_04_learning_path.md
│   └── week_04_assignment.md
├── 01 sessions/
│   ├── 01_sensors_measurements_and_units.md
│   ├── 02_sampling_intervals_time_series_and_data_capture.md
│   ├── 03_sensor_interfaces_pinouts_and_measurement_tables.md
│   ├── 04_multi_sensor_reading_labeled_output_and_units.md
│   ├── 05_csv_logging_evidence_capture_and_sample_discipline.md
│   ├── 06_classification_alert_logic_and_calibration_thinking.md
│   └── 07_noise_repeatability_and_data_quality_limitations.md
├── 02 labs/
│   └── lab_01_environmental_data_acquisition_station.md
├── 03 templates/
│   ├── data_quality_notes_template.md
│   ├── evidence_index_template.md
│   ├── git_command_log_template.md
│   ├── git_commit_history_template.md
│   ├── sample_readings_csv_template.md
│   ├── sampling_plan_template.md
│   ├── sensor_table_template.md
│   ├── serial_output_capture_template.md
│   ├── test_log_template.md
│   ├── troubleshooting_log_template.md
│   └── weekly_report_template.md
├── 04 rubrics/
│   └── week_04_rubric.md
└── 05 references/
    └── week_04_references.md
```

---

## 4. Required Sessions

Complete the sessions in order.

| Session | Title | Primary Outcome |
|---:|---|---|
| 01 | Sensors, Measurements, and Units | Understand what sensors produce and why units matter. |
| 02 | Sampling Intervals, Time-Series Thinking, and Data Capture | Set a repeatable measurement rhythm. |
| 03 | Sensor Interfaces, Pinouts, and Measurement Tables | Document how the sensors are connected and what they measure. |
| 04 | Multi-Sensor Reading, Labeled Output, and Units | Build readable data output from more than one sensor. |
| 05 | CSV Logging, Evidence Capture, and Sample Discipline | Save repeated readings in a reviewable format. |
| 06 | Classification, Alert Logic, and Calibration Thinking | Interpret measurements instead of only reporting them. |
| 07 | Noise, Repeatability, and Data Quality Limitations | Evaluate whether the measurements are trustworthy and explain their limits. |

---

## 5. Required Lab

The required lab is:

```text
02 labs/lab_01_environmental_data_acquisition_station.md
```

The intern must build an Environmental Data Acquisition Station that satisfies the following:

1. Reads at least two sensor values.
2. Prints sample number or timestamp.
3. Collects at least 50 samples.
4. Classifies one measurement into a named state.
5. Triggers at least one alert.
6. Saves or copies the data into a CSV-style file.
7. Documents the sampling interval and assumptions.
8. Writes data-quality notes.

---

## 6. Required Evidence

Every major claim must be supported by a file, screenshot, or code artifact.

Required evidence files:

```text
README.md
code/environmental_data_acquisition_station/environmental_data_acquisition_station.ino
diagrams/wiring_diagram.png
docs/sensor_table.md
docs/sampling_plan.md
docs/data_quality_notes.md
docs/debugging_notes.md
docs/git_commit_history.md
evidence/evidence_index.md
evidence/setup_photo.jpg
evidence/serial_output_capture.md
evidence/sample_readings.csv
test_logs/test_log.md
weekly_report.md
```

Recommended supporting evidence:

```text
optional chart image showing one reading over time
optional short demo video showing sampling and alert behavior
optional docs/git_command_log.md when Git is still new or setup problems appear
```

---

## 7. Required Repository Structure for Intern Work

The intern should create this working structure:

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

## 8. Recommended Sequence

1. Read this README.
2. Follow `week_04_learning_path.md`.
3. Complete each session in order.
4. Create the repository structure before wiring the sensors.
5. If Git is still new, use the Git command log template while setting up the repository.
6. Complete the lab.
7. Save at least 50 readings in a CSV-style file.
8. Document data quality observations.
9. Update the evidence index.
10. Complete the weekly report.
11. Perform mentor or self-review using the rubric.

---

## 9. Estimated Time Commitment

Recommended time for Week 04:

| Phase | Estimated Time |
|---|---:|
| Orientation and planning | 1-2 hours |
| Sensor wiring and validation | 2-4 hours |
| Code implementation and output formatting | 3-5 hours |
| Data capture and logging | 2-4 hours |
| Data-quality interpretation and reporting | 2-4 hours |
| Review and reflection | 1-2 hours |

Total recommended time: **11-21 hours**.

---

## 10. Completion Criteria

Week 04 is complete only when:

1. The data acquisition station works or the failure is honestly documented.
2. Two sensor values are read and labeled.
3. At least 50 samples are captured.
4. A CSV-style data file exists.
5. One measurement is classified into a named state.
6. At least one alert condition is visible.
7. Data-quality notes discuss stability, noise, or limitations.
8. The weekly report is complete.
9. The intern can explain why the measurements are useful and what their limits are.

---

## 11. Closing Direction

This week shifts the program from isolated readings into measurement discipline.

The value is not only that the sensors work.

The value is that the intern can show how the readings were collected, what they mean, and how much confidence the reviewer should place in them.