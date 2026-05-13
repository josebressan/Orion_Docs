# Session 03 - Design Decisions, Tradeoffs, and Rationale

## 1. Session Mission

Learn how to capture why the design took its current form instead of pretending every choice was automatic.

## 2. What This Concept Means

Design decisions explain what was chosen, what alternatives existed, and what tradeoff mattered.

## 3. Why This Matters

Without rationale, the reviewer sees what the system is but not why it became that version.

## 4. Historical or Origin Context

Engineering documentation improved when teams started recording decision context instead of only final diagrams and code.

## 5. Professional Context

Decision logs are useful in design reviews, system architecture work, and long-lived projects.

## 6. Core Vocabulary

- decision
- alternative
- tradeoff
- rationale
- revision

## 7. Beginner-Friendly Explanation

A design decision answers: why did we choose this approach instead of another one?

## 8. Engineering-Level Explanation

Tradeoffs often involve complexity, time, cost, performance, or reliability.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Describe choice -> Note alternatives -> Explain tradeoff -> Record selected path
```

## 10. Line-by-Line or Part-by-Part Explanation

`choice` is what you selected.

`alternative` is what you did not use.

`tradeoff` is the reason the selection mattered.

## 11. Guided Examples

Choosing an ESP32 web server over an MQTT path may reduce broker setup complexity while limiting architectural realism.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain what a design tradeoff is.

#### B. Technical Exercise

Write two real decisions from the selected project.

#### C. Engineering Interpretation

Explain what was gained and what was given up.

#### D. Evidence to Save

Save the note in `docs/design_decision_log.md`.

## 13. Apply This Session to the Weekly Lab

Write at least five design decision entries for the selected project.

## 14. Required Evidence

- `docs/design_decision_log.md`

## 15. Validation Checklist

- Are alternatives mentioned?
- Is the tradeoff explained?
- Does the rationale sound credible?

## 16. Common Mistakes

- Writing only the final choice.
- Recording no tradeoff.

## 17. Consequences of Misuse or Misunderstanding

Weak decision records make the review package look shallow.

## 18. Mentor or Self-Review Questions

1. Which decision mattered most?
2. What tradeoff was hardest?
3. What would you change if you had more time?

## 19. Reflection Prompt

What did the design decision log reveal about your project that was not obvious from the code alone?

## 20. Interview Explanation

> In Week 07, I documented design decisions and tradeoffs so the selected project could be reviewed as a deliberate engineering solution rather than only a finished result.

## 21. Completion Criteria

This session is complete when at least five design decisions and their tradeoffs are documented clearly.

## 22. Closing Mentor Note

Design quality is easier to trust when the reasoning is visible.