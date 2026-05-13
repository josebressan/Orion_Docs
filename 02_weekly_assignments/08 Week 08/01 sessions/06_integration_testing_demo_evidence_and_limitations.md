# Session 06 - Integration Testing, Demo Evidence, and Limitations

## 1. Session Mission

Learn how to validate the integrated prototype as a system and capture honest demo evidence and limitation notes.

## 2. What This Concept Means

The prototype should be tested as a complete system, not only as separate subsystems.

## 3. Why This Matters

Integration tests reveal issues that smaller tests may hide.

## 4. Historical or Origin Context

System-level validation became critical as prototypes needed to show coordinated behavior rather than isolated features.

## 5. Professional Context

Integration testing matters in product prototypes, robotics, IoT systems, and automation demos.

## 6. Core Vocabulary

- integration test
- demo evidence
- limitation
- coordinated behavior
- end-to-end flow

## 7. Beginner-Friendly Explanation

The full prototype should be tested like a real system, and the results should be preserved as evidence.

## 8. Engineering-Level Explanation

Integration evidence is stronger when it shows startup, normal operation, alert behavior, and limitations clearly.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Run startup -> Run normal state -> Trigger alert -> Record evidence -> Document limitation
```

## 10. Line-by-Line or Part-by-Part Explanation

`demo evidence` proves the integrated behavior was actually observed.

`limitation` explains what the prototype does not yet solve.

## 11. Guided Examples

A good demo may show startup, normal state, alert transition, and recovery or limitation.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain what makes a strong integration demo.

#### B. Technical Exercise

List the scenes or states the demo should show.

#### C. Engineering Interpretation

Explain which limitation is most important to say out loud.

#### D. Evidence to Save

Save the note in `evidence/demo_capture.md`.

## 13. Apply This Session to the Weekly Lab

Run the integration tests and capture demo evidence before treating the prototype as complete.

## 14. Required Evidence

- `test_logs/integration_test_log.md`
- `evidence/demo_capture.md`
- `docs/known_limitations.md`

## 15. Validation Checklist

- Are the full-system tests recorded?
- Does the demo show meaningful behavior?
- Are limitations documented honestly?

## 16. Common Mistakes

- Showing only the best-case path.
- Leaving limitations out because the demo looks good.

## 17. Consequences of Misuse or Misunderstanding

Weak integration evidence makes the prototype look less trustworthy.

## 18. Mentor or Self-Review Questions

1. What does the demo prove?
2. What does it not prove?
3. Which limitation matters most?

## 19. Reflection Prompt

What did the system-level demo reveal that subsystem testing alone did not show?

## 20. Interview Explanation

> In Week 08, I validated the smart device as a complete system and documented both its demonstrated behavior and its remaining limitations.

## 21. Completion Criteria

This session is complete when the integration tests, demo evidence, and limitations are documented clearly.

## 22. Closing Mentor Note

An honest limitation note often makes a prototype more credible, not less.