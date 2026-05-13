# Session 03 - Sensor Interfaces, Pinouts, and Measurement Tables

## 1. Session Mission

Learn how to document sensor connections and measurement metadata before the system becomes harder to debug.

## 2. What This Concept Means

A sensor table captures what the sensor measures, how it connects, which units it uses, and any important notes.

## 3. Why This Matters

If the wiring exists physically but the measurement metadata is missing, the project becomes harder to review and reproduce.

## 4. Historical or Origin Context

Engineering tables became standard because repeatable work depends on documented assumptions.

## 5. Professional Context

Technicians, test engineers, and embedded developers use interface tables to avoid wiring confusion and misinterpretation.

## 6. Core Vocabulary

- pinout
- interface
- units
- range
- notes

## 7. Beginner-Friendly Explanation

The sensor table is a compact way to explain what each sensor is, how it connects, and what kind of data it provides.

## 8. Engineering-Level Explanation

Measurement tables reduce ambiguity by combining hardware connection details with measurement meaning.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
List sensor -> List interface -> List pinout -> List units -> Add expected range and notes
```

## 10. Line-by-Line or Part-by-Part Explanation

`sensor` names the device.

`interface` identifies how it communicates.

`units` show how the reading should be interpreted.

## 11. Guided Examples

A DHT sensor may report temperature and humidity.

An analog light sensor may report ADC counts unless converted further.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain what a sensor table is.

#### B. Technical Exercise

Create one row for each Week 04 sensor.

#### C. Engineering Interpretation

Explain which field in the table will help most during debugging.

#### D. Evidence to Save

Save the table in `docs/sensor_table.md`.

### Level 2 - Intermediate

#### A. Concept Check

Explain why interface and units should appear in the same table.

#### B. Technical Exercise

Add notes for expected range and limitations.

#### C. Engineering Interpretation

Explain how the table would help another reviewer reproduce the setup.

#### D. Evidence to Save

Save the note in `README.md`.

## 13. Apply This Session to the Weekly Lab

Create the sensor table before the final measurement run.

## 14. Required Evidence

- `docs/sensor_table.md`
- `diagrams/wiring_diagram.png`

## 15. Validation Checklist

- Are both sensors documented?
- Are the interfaces and units listed?
- Are the notes useful for a reviewer?

## 16. Common Mistakes

- Listing the sensor name but not the interface.
- Ignoring the expected range or notes column.

## 17. Consequences of Misuse or Misunderstanding

Poor sensor documentation slows debugging and weakens measurement credibility.

## 18. Mentor or Self-Review Questions

1. What is the interface for each sensor?
2. Which units are used?
3. What notes matter most?

## 19. Reflection Prompt

What detail in your sensor table seemed small at first but became important later?

## 20. Interview Explanation

> In Week 04, I used a sensor table to make the measurement setup reviewable and reproducible instead of relying on memory alone.

## 21. Completion Criteria

This session is complete when the sensor table explains the devices, interfaces, units, and notes clearly.

## 22. Closing Mentor Note

Good measurement work is easier to trust when the setup is documented before the data is interpreted.