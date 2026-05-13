# Session 07 - Noise, Repeatability, and Data Quality Limitations

## 1. Session Mission

Learn how to judge whether the collected measurements are stable enough to be useful and honest enough to be trusted.

## 2. What This Concept Means

Data quality means asking whether the measurements are repeatable, noisy, incomplete, or limited by the setup.

## 3. Why This Matters

Engineering evidence becomes stronger when the intern explains not only what worked, but also what uncertainty remained.

## 4. Historical or Origin Context

Measurement science improved when engineers began documenting uncertainty and limitations instead of treating every reading as equally reliable.

## 5. Professional Context

Data-quality thinking appears in instrumentation, test engineering, environmental monitoring, and product validation.

## 6. Core Vocabulary

- noise
- repeatability
- stability
- limitation
- observation

## 7. Beginner-Friendly Explanation

Sensors rarely produce perfectly clean data. Small changes, jumps, or odd readings may appear.

## 8. Engineering-Level Explanation

The engineer should identify what the readings suggest, what the readings do not yet prove, and which parts of the setup may have limited accuracy.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Review sample file -> Look for patterns -> Note jumps or instability -> Compare repeated behavior -> Document limitations honestly
```

## 10. Line-by-Line or Part-by-Part Explanation

`noise` means unwanted variation.

`repeatability` means similar behavior across repeated conditions.

`limitation` means a reason the measurement may not fully represent reality.

## 11. Guided Examples

Temperature may drift slowly if the room changes.

Ultrasonic distance may jump if the target surface changes angle.

Analog light sensor values may vary because of ambient conditions.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain what noise means.

#### B. Technical Exercise

Find one example of a change or jump in the data.

#### C. Engineering Interpretation

Explain whether the change seems expected or suspicious.

#### D. Evidence to Save

Save the note in `docs/data_quality_notes.md`.

### Level 2 - Intermediate

#### A. Concept Check

Explain what repeatability means.

#### B. Technical Exercise

Describe whether repeated readings under similar conditions looked similar.

#### C. Engineering Interpretation

Explain what limitation matters most in your setup.

#### D. Evidence to Save

Save the explanation in `weekly_report.md`.

## 13. Apply This Session to the Weekly Lab

Review the saved sample data and write honest notes about what looks stable, unstable, or limited.

## 14. Required Evidence

- `docs/data_quality_notes.md`
- `evidence/sample_readings.csv`

## 15. Validation Checklist

- Are data-quality observations documented?
- Is at least one limitation named clearly?
- Can the intern explain why the readings are useful but not perfect?

## 16. Common Mistakes

- Treating all readings as equally reliable.
- Ignoring noise or instability because the system mostly worked.

## 17. Consequences of Misuse or Misunderstanding

Overconfident measurement claims make the engineering package less trustworthy.

## 18. Mentor or Self-Review Questions

1. What evidence suggests the measurements are stable?
2. What evidence suggests noise or variation?
3. What limitation matters most?

## 19. Reflection Prompt

What did you learn once you started judging the quality of the measurements instead of only collecting them?

## 20. Interview Explanation

> In Week 04, I did not stop at collecting data. I reviewed the sample set for repeatability, noise, and limitations and documented what the measurements could and could not support.

## 21. Completion Criteria

This session is complete when the data-quality note identifies at least one observation about stability or noise and at least one important limitation.

## 22. Closing Mentor Note

Good measurement work includes uncertainty, not only output.