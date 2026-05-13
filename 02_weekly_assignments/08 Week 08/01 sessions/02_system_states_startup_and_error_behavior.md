# Session 02 - System States, Startup, and Error Behavior

## 1. Session Mission

Learn how to define the full-system states and explain what the prototype should do at startup and during error conditions.

## 2. What This Concept Means

System states describe the major operating conditions of the integrated prototype.

## 3. Why This Matters

Named states make the system easier to review, test, and troubleshoot.

## 4. Historical or Origin Context

State-based design became essential as embedded systems needed clearer behavior across normal and abnormal conditions.

## 5. Professional Context

State thinking matters in automation, robotics, smart devices, and control systems.

## 6. Core Vocabulary

- startup
- normal state
- alert state
- error state
- transition

## 7. Beginner-Friendly Explanation

The system should have named states that explain what it is doing and why.

## 8. Engineering-Level Explanation

The state model makes it easier to test expected transitions and reason about failure behavior.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Define startup -> Define normal -> Define alert -> Define error -> Define transitions
```

## 10. Line-by-Line or Part-by-Part Explanation

`startup` is the first condition after power-up.

`transition` is what causes the system to move between states.

## 11. Guided Examples

States may include STARTUP, NORMAL, ALERT, and ERROR.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain why named states help integration.

#### B. Technical Exercise

List the Week 08 states.

#### C. Engineering Interpretation

Explain what event moves the system into ALERT.

#### D. Evidence to Save

Save the note in `docs/state_table.md`.

## 13. Apply This Session to the Weekly Lab

Create the state table before running the full integration test set.

## 14. Required Evidence

- `docs/state_table.md`
- `evidence/startup_diagnostics_capture.md`

## 15. Validation Checklist

- Are at least three states documented?
- Is startup behavior explained?
- Is error or failure behavior acknowledged?

## 16. Common Mistakes

- Describing behavior with no named states.
- Leaving error behavior undefined.

## 17. Consequences of Misuse or Misunderstanding

Weak state definition makes integration testing less precise and troubleshooting slower.

## 18. Mentor or Self-Review Questions

1. What states exist?
2. What happens at startup?
3. What event causes an alert or error state?

## 19. Reflection Prompt

What part of the prototype became easier to explain once you defined the system states explicitly?

## 20. Interview Explanation

> In Week 08, I used named system states to make the integrated prototype easier to test, explain, and troubleshoot.

## 21. Completion Criteria

This session is complete when the startup, normal, alert, and failure behavior are documented clearly enough for review.

## 22. Closing Mentor Note

State clarity is one of the simplest ways to make integration stronger.