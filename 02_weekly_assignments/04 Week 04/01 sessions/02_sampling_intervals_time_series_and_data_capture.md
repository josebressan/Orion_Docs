# Session 02 - Sampling Intervals, Time-Series Thinking, and Data Capture

## 1. Session Mission

Learn how to choose a predictable sampling interval and understand why repeated measurements form a time-based story.

## 2. What This Concept Means

Data acquisition depends not only on what is measured, but also on when and how often it is measured.

## 3. Why This Matters

If the sampling rhythm is inconsistent or undocumented, it becomes harder to compare readings and judge stability.

## 4. Historical or Origin Context

Measurement systems improved when engineers moved from isolated observations to repeatable, time-based data collection.

## 5. Professional Context

Sampling intervals matter in automation, logging systems, industrial monitoring, and test engineering.

## 6. Core Vocabulary

- sampling interval
- sample number
- timestamp
- time series
- capture window

## 7. Beginner-Friendly Explanation

Sampling interval means how long the system waits between readings.

## 8. Engineering-Level Explanation

A predictable interval helps the reviewer understand whether the sensor output changed because the environment changed or because the measurement process changed.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Choose interval -> Document reason -> Collect samples -> Compare stability over time
```

## 10. Line-by-Line or Part-by-Part Explanation

`interval` controls how often readings are taken.

`sample number` helps the reviewer follow the capture sequence.

`time series` means readings can be evaluated across repeated steps.

## 11. Guided Examples

A two-second interval is simple to explain and review.

A very fast interval may create noisy data that is harder for a beginner to interpret.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain what a sampling interval is.

#### B. Technical Exercise

Choose an interval for Week 04.

#### C. Engineering Interpretation

Explain why the chosen interval fits your sensors.

#### D. Evidence to Save

Save the plan in `docs/sampling_plan.md`.

### Level 2 - Intermediate

#### A. Concept Check

Explain why sample numbers help during review.

#### B. Technical Exercise

Write how many total samples will be captured.

#### C. Engineering Interpretation

Explain what could go wrong if the interval changes by accident.

#### D. Evidence to Save

Save the note in `README.md`.

## 13. Apply This Session to the Weekly Lab

Choose a predictable interval and use it consistently while capturing at least 50 samples.

## 14. Required Evidence

- `docs/sampling_plan.md`
- `evidence/sample_readings.csv`

## 15. Validation Checklist

- Is the sampling interval documented?
- Does the sample file reflect repeated measurements?
- Can the intern explain why this interval was chosen?

## 16. Common Mistakes

- Choosing an interval but not documenting it.
- Capturing too few readings to support interpretation.

## 17. Consequences of Misuse or Misunderstanding

Weak sampling discipline makes the collected data harder to compare or trust.

## 18. Mentor or Self-Review Questions

1. What interval did you use?
2. Why did you choose it?
3. How many samples did you capture?

## 19. Reflection Prompt

What changed once you stopped thinking about single readings and started thinking about repeated measurements over time?

## 20. Interview Explanation

> In Week 04, I used a documented sampling interval so the collected sensor data could be reviewed as a time-based measurement set instead of a few disconnected values.

## 21. Completion Criteria

This session is complete when the interval, sample count target, and reasoning are documented clearly.

## 22. Closing Mentor Note

Repeatable data capture starts with a repeatable timing decision.