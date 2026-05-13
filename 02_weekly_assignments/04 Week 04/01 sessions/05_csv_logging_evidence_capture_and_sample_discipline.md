# Session 05 - CSV Logging, Evidence Capture, and Sample Discipline

## 1. Session Mission

Learn how to preserve repeated measurements in a reviewable format instead of relying only on live serial output.

## 2. What This Concept Means

CSV-style logging turns repeated readings into a file that another reviewer can inspect, sort, chart, or compare.

## 3. Why This Matters

Engineering evidence is stronger when the data can be reopened and reviewed later.

## 4. Historical or Origin Context

Data logging became a standard part of engineering work because live observation alone is hard to audit or reproduce.

## 5. Professional Context

Technicians and engineers often save measurements to CSV-style formats so the data can be reviewed outside the hardware session.

## 6. Core Vocabulary

- CSV
- log
- sample set
- evidence
- capture discipline

## 7. Beginner-Friendly Explanation

If the readings disappear when the serial window closes, the evidence becomes weaker.

## 8. Engineering-Level Explanation

Sample files allow the reviewer to inspect stability, jumps, trends, and missing values after the live run is over.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Choose columns -> Capture labeled rows -> Save at least 50 samples -> Preserve file for review
```

## 10. Line-by-Line or Part-by-Part Explanation

`columns` define the structure of the saved data.

`sample count` defines how much evidence exists.

`preserve file` means the evidence is still available after the live run ends.

## 11. Guided Examples

Possible columns:

```text
sample,temp_c,humidity_pct,light_adc,state,alert
```

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain what CSV-style means.

#### B. Technical Exercise

Write the planned column names.

#### C. Engineering Interpretation

Explain why the column order matters.

#### D. Evidence to Save

Save the plan in `evidence/sample_readings.csv`.

### Level 2 - Intermediate

#### A. Concept Check

Explain why 50 samples are stronger than a few example lines.

#### B. Technical Exercise

Capture and preserve the full sample set.

#### C. Engineering Interpretation

Explain what later review becomes possible because the file exists.

#### D. Evidence to Save

Save the note in `weekly_report.md`.

## 13. Apply This Session to the Weekly Lab

Create and save the sample file before writing final conclusions about data quality.

## 14. Required Evidence

- `evidence/sample_readings.csv`
- `evidence/serial_output_capture.md`

## 15. Validation Checklist

- Does the file contain at least 50 samples?
- Are the columns understandable?
- Can another reviewer open it and interpret the fields?

## 16. Common Mistakes

- Capturing too few readings.
- Saving unlabeled columns.

## 17. Consequences of Misuse or Misunderstanding

Weak logging discipline makes it harder to prove what actually happened during the measurement run.

## 18. Mentor or Self-Review Questions

1. What columns appear in the sample file?
2. Why is the file useful after the live run ends?
3. What could another reviewer do with the data?

## 19. Reflection Prompt

What became easier to notice once the readings were saved into a file instead of only watched live?

## 20. Interview Explanation

> In Week 04, I captured repeated sensor output into a CSV-style file so the measurements could be reviewed, compared, and interpreted after the live run ended.

## 21. Completion Criteria

This session is complete when the Week 04 sample file contains readable columns and at least 50 saved samples.

## 22. Closing Mentor Note

Data becomes stronger evidence when it survives beyond the terminal window.