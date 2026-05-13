# Session 04 - Multi-Sensor Reading, Labeled Output, and Units

## 1. Session Mission

Learn how to build readable output from more than one sensor without forcing the reviewer to guess what each number means.

## 2. What This Concept Means

Multi-sensor reading means the system collects more than one measurement channel and prints each clearly.

## 3. Why This Matters

Readable output is one of the fastest ways to show whether the system is really measuring what the engineer thinks it is measuring.

## 4. Historical or Origin Context

Instrumentation systems became easier to use when outputs moved from unlabeled raw values to structured, named fields.

## 5. Professional Context

Labeled diagnostics are common in test systems, production tools, and remote telemetry.

## 6. Core Vocabulary

- labeled output
- field
- sample row
- unit
- diagnostics

## 7. Beginner-Friendly Explanation

If the output shows only numbers, the reviewer has to guess which sensor each number belongs to.

## 8. Engineering-Level Explanation

Readable field names and units make it easier to validate, compare, and troubleshoot measurements.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Read sensor 1 -> Read sensor 2 -> Print labels -> Print units -> Include sample number or timestamp
```

## 10. Line-by-Line or Part-by-Part Explanation

`sample number` shows sequence.

`label` shows which sensor produced the value.

`unit` shows how to interpret the value.

## 11. Guided Examples

Example output row:

```text
Sample 12 | Temp: 24.3 C | Humidity: 51 % | Light: 640 ADC | State: NORMAL | Alert: OFF
```

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain why labels matter.

#### B. Technical Exercise

Draft one sample output row.

#### C. Engineering Interpretation

Explain what would be ambiguous without labels.

#### D. Evidence to Save

Save the capture in `evidence/serial_output_capture.md`.

### Level 2 - Intermediate

#### A. Concept Check

Explain why units should appear in the output instead of only in a report.

#### B. Technical Exercise

Add sample number or timestamp to the output.

#### C. Engineering Interpretation

Explain how that helps later review.

#### D. Evidence to Save

Save the output in `README.md`.

## 13. Apply This Session to the Weekly Lab

Build clear multi-sensor output before the full 50-sample capture begins.

## 14. Required Evidence

- `evidence/serial_output_capture.md`
- `code/environmental_data_acquisition_station/environmental_data_acquisition_station.ino`

## 15. Validation Checklist

- Are all sensor fields labeled?
- Are units visible?
- Is the sample sequence visible?

## 16. Common Mistakes

- Printing values with no labels.
- Printing labels with inconsistent order.

## 17. Consequences of Misuse or Misunderstanding

Unclear output weakens reviewability and makes the data harder to trust.

## 18. Mentor or Self-Review Questions

1. What does each output field represent?
2. Why include units in the row itself?
3. How does the sample number help?

## 19. Reflection Prompt

What part of your output became clearer once you rewrote it for another reviewer instead of only for yourself?

## 20. Interview Explanation

> In Week 04, I turned multi-sensor readings into labeled, unit-aware output so another engineer could interpret the measurements without guessing.

## 21. Completion Criteria

This session is complete when the system prints readable multi-sensor rows with labels, units, and sample sequence information.

## 22. Closing Mentor Note

Readable output is not decoration. It is part of the engineering evidence.