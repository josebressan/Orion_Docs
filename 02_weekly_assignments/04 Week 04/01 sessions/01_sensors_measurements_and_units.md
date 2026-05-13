# Session 01 - Sensors, Measurements, and Units

## 1. Session Mission

Understand what a sensor measures, what the output represents, and why units matter in engineering work.

## 2. What This Concept Means

Sensors convert physical conditions into electrical or digital values that a controller can read.

## 3. Why This Matters

A sensor reading is only useful when the engineer knows what physical quantity it represents and which units apply.

## 4. Historical or Origin Context

Measurement systems became reliable only when physical readings were tied to known quantities and units instead of vague labels.

## 5. Professional Context

Engineers use sensors in test systems, controls, robotics, industrial monitoring, and environmental systems.

## 6. Core Vocabulary

- sensor
- measurement
- unit
- reading
- signal
- range

## 7. Beginner-Friendly Explanation

A sensor is a device that helps the board detect part of the physical world, such as temperature, humidity, distance, or light level.

## 8. Engineering-Level Explanation

Sensor outputs can be analog or digital, direct or processed, and only become meaningful when they are paired with documented units, ranges, and interpretation rules.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

Use this workflow:

```text
Identify quantity -> Identify unit -> Identify expected range -> Read sensor -> Label output clearly
```

## 10. Line-by-Line or Part-by-Part Explanation

`quantity` means what physical property is being measured.

`unit` means how the measurement is expressed.

`expected range` means the values that seem reasonable in the test environment.

## 11. Guided Examples

Temperature may be reported in degrees Celsius.

Distance may be reported in centimeters.

Light sensor values may be raw ADC counts unless converted.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain what a sensor does.

#### B. Technical Exercise

Name the two sensors selected for Week 04.

#### C. Engineering Interpretation

Explain why units should appear in the output.

#### D. Evidence to Save

Save the notes in `docs/sensor_table.md`.

### Level 2 - Intermediate

#### A. Concept Check

Explain what physical quantity each selected sensor measures.

#### B. Technical Exercise

Write the unit and expected range for each sensor.

#### C. Engineering Interpretation

Explain what would make a reading look unreasonable.

#### D. Evidence to Save

Save the reasoning in `README.md`.

## 13. Apply This Session to the Weekly Lab

Select two sensors and document the measured quantity and unit before collecting data.

## 14. Required Evidence

- `docs/sensor_table.md`
- `README.md`

## 15. Validation Checklist

- Are the sensors named clearly?
- Are the units documented?
- Are the expected ranges noted?

## 16. Common Mistakes

- Printing values without units.
- Confusing raw values with physical quantities.

## 17. Consequences of Misuse or Misunderstanding

Weak sensor interpretation makes the data difficult to trust or explain.

## 18. Mentor or Self-Review Questions

1. What does each sensor measure?
2. Which units are used?
3. What range seems reasonable?

## 19. Reflection Prompt

How did documenting units change the way you looked at the sensor output?

## 20. Interview Explanation

> In Week 04, I treated each sensor reading as a real measurement with a physical meaning and unit, not only as a number from the microcontroller.

## 21. Completion Criteria

This session is complete when the selected sensors, units, and expected ranges are documented clearly.

## 22. Closing Mentor Note

If the unit is missing, the measurement is weaker than it appears.