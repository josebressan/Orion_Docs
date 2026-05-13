# Week 04 Learning Path - Sensors, Data Acquisition & Measurement Quality

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 04  
**Main Lab:** Environmental Data Acquisition Station  
**Purpose:** Guide the intern through sensor selection, sampling discipline, measurement capture, alert logic, data-quality evaluation, and evidence-driven reporting.

---

## 1. How to Use This Learning Path

This learning path is the recommended workflow for completing Week 04.

The intern should not begin by copying sensor code and immediately collecting random output.

The intern should first understand the measurements, document the sensors and units, choose a sampling interval, capture data in a repeatable way, and then evaluate the quality of the measurements.

Every major concept should follow this cycle:

```text
Understand -> Plan -> Measure -> Capture -> Interpret -> Validate -> Document -> Explain
```

---

## 2. Weekly Learning Outcomes

By the end of Week 04, the intern should be able to:

1. Explain what each sensor measures and which units are relevant.
2. Read at least two sensors and print labeled values.
3. Set and document a predictable sampling interval.
4. Save at least 50 samples in a CSV-style format.
5. Classify one measurement into a named state.
6. Trigger an alert condition.
7. Write data-quality notes about noise, repeatability, or limitations.
8. Explain why the measurements are useful and what they do not yet prove.

---

## 3. Phase-Based Weekly Flow

## Phase 1 - Orientation and Measurement Framing

**Recommended time:** 1-2 hours  
**Primary files:** `README.md`, `01_sensors_measurements_and_units.md`

### Goals

- Understand the Week 04 mission.
- Select the two sensors.
- Identify the measurement units and what they mean physically.

### Required actions

1. Read `README.md`.
2. Read `01_sensors_measurements_and_units.md`.
3. Select at least two sensors.
4. Begin `docs/sensor_table.md`.

### Evidence to save

```text
README.md
docs/sensor_table.md
```

---

## Phase 2 - Sampling and Measurement Planning

**Recommended time:** 1-2 hours  
**Primary files:** `02_sampling_intervals_time_series_and_data_capture.md`, `03_sensor_interfaces_pinouts_and_measurement_tables.md`

### Goals

- Define how often readings should be taken.
- Document the wiring and measurement assumptions.

### Required actions

1. Choose a predictable sampling interval.
2. Create `docs/sampling_plan.md`.
3. Finish the sensor table.
4. Document the wiring plan.

### Evidence to save

```text
docs/sampling_plan.md
docs/sensor_table.md
diagrams/wiring_diagram.png
```

---

## Phase 3 - Multi-Sensor Reading and Labeled Output

**Recommended time:** 2-4 hours  
**Primary files:** `04_multi_sensor_reading_labeled_output_and_units.md`

### Goals

- Read both sensors.
- Print labeled rows with units.

### Required actions

1. Wire the sensors.
2. Create the Week 04 code file.
3. Print labeled output for both sensors.
4. Capture serial output.

### Evidence to save

```text
code/environmental_data_acquisition_station/environmental_data_acquisition_station.ino
evidence/serial_output_capture.md
evidence/setup_photo.jpg
```

---

## Phase 4 - CSV Logging and Sample Capture

**Recommended time:** 2-3 hours  
**Primary files:** `05_csv_logging_evidence_capture_and_sample_discipline.md`

### Goals

- Record at least 50 samples.
- Preserve them in a reviewable format.

### Required actions

1. Capture at least 50 samples.
2. Save them into `evidence/sample_readings.csv`.
3. Confirm the columns are understandable.

### Evidence to save

```text
evidence/sample_readings.csv
evidence/serial_output_capture.md
```

---

## Phase 5 - Classification, Alerts, and Data Interpretation

**Recommended time:** 2-3 hours  
**Primary files:** `06_classification_alert_logic_and_calibration_thinking.md`

### Goals

- Interpret at least one reading.
- Trigger an alert condition.

### Required actions

1. Choose one measurement to classify.
2. Add named states such as COOL, NORMAL, or WARM.
3. Add one alert condition.
4. Capture evidence of the alert behavior.

### Evidence to save

```text
evidence/serial_output_capture.md
test_logs/test_log.md
```

---

## Phase 6 - Data Quality Review and Documentation

**Recommended time:** 2-3 hours  
**Primary files:** `07_noise_repeatability_and_data_quality_limitations.md`

### Goals

- Evaluate the measurements.
- Record noise, jumps, missing values, or limitations.

### Required actions

1. Review the sample file.
2. Write `docs/data_quality_notes.md`.
3. Complete the test log.
4. Update the evidence index.

### Evidence to save

```text
docs/data_quality_notes.md
evidence/evidence_index.md
test_logs/test_log.md
```

---

## Phase 7 - Mentor Review and Reflection

**Recommended time:** 1-2 hours  
**Primary files:** `week_04_assignment.md`, `week_04_rubric.md`

### Goals

- Review the data acquisition package honestly.
- Practice explaining the quality of the measurements.

### Required actions

1. Complete the weekly report.
2. Perform mentor or self-review.
3. Answer the mentor review questions.
4. Write the reflection prompt.

### Evidence to save

```text
weekly_report.md
docs/debugging_notes.md
docs/git_commit_history.md
```

---

## 4. Final Readiness Checkpoint

Before Week 04 is considered complete, the intern should be able to:

1. explain what each sensor measures and which units are reported
2. show the sample file and explain the sampling interval
3. explain the classification logic and alert logic
4. discuss at least one observation about noise, repeatability, or measurement limits
5. point to the files that prove the work was done and documented honestly