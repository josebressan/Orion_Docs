# Session 07 - Troubleshooting Jitter, Power, and Direction Failures

## 1. Session Mission

Learn how to diagnose common actuator-control failures using observations and targeted tests instead of random changes.

## 2. What This Concept Means

Actuator failures may come from code, power, wiring, limits, or mechanical assumptions.

## 3. Why This Matters

Motion problems often look dramatic but are still best solved through structured reasoning.

## 4. Historical or Origin Context

Complex motion systems have always required disciplined troubleshooting because multiple failure causes can appear similar at first.

## 5. Professional Context

Troubleshooting matters in robotics, manufacturing equipment, and prototype development.

## 6. Core Vocabulary

- jitter
- insufficient power
- reversed direction
- wrong pin
- reasoning chain

## 7. Beginner-Friendly Explanation

If the actuator jitters, moves the wrong way, or behaves inconsistently, the engineer should narrow the cause with one test at a time.

## 8. Engineering-Level Explanation

The troubleshooting path should distinguish between command logic problems, power problems, wiring problems, and mechanical assumption problems.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Problem -> Observation -> Hypothesis -> Test -> Result -> Fix -> Lesson Learned
```

## 10. Line-by-Line or Part-by-Part Explanation

`problem` is the visible failure.

`observation` is what the system actually did.

`hypothesis` is the likely cause.

## 11. Guided Examples

Servo jitter may suggest weak power or noisy signal conditions.

Reversed direction may suggest the logic or wiring path needs correction.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain what jitter means.

#### B. Technical Exercise

Write one real Week 05 failure statement.

#### C. Engineering Interpretation

Explain the first likely cause you would test.

#### D. Evidence to Save

Save the record in `docs/debugging_notes.md`.

## 13. Apply This Session to the Weekly Lab

Record at least one real troubleshooting case using the full reasoning chain.

## 14. Required Evidence

- `docs/debugging_notes.md`
- `test_logs/motion_test_log.md`

## 15. Validation Checklist

- Is the problem named clearly?
- Is the observation specific?
- Is the fix or conclusion supported by a targeted test?

## 16. Common Mistakes

- Changing several things at once.
- Blaming the code before checking power assumptions.

## 17. Consequences of Misuse or Misunderstanding

Weak troubleshooting makes the motion package look accidental instead of engineered.

## 18. Mentor or Self-Review Questions

1. What failed?
2. What observation changed your understanding?
3. What fix or conclusion followed from the test?

## 19. Reflection Prompt

How did your troubleshooting process change once you forced yourself to test one likely cause at a time?

## 20. Interview Explanation

> In Week 05, I documented actuator troubleshooting as a reasoning chain so the motion result could be explained and trusted, not only observed.

## 21. Completion Criteria

This session is complete when at least one real motion-control troubleshooting case is documented clearly.

## 22. Closing Mentor Note

A motion system that fails honestly and is diagnosed clearly still teaches strong engineering habits.