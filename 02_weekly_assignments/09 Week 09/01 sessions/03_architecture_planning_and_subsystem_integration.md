# Session 03 - Architecture Planning and Subsystem Integration

## 1. Session Mission

Learn how to structure the capstone prototype as an integrated system with clear parts and interactions.

## 2. What This Concept Means

Architecture planning makes the capstone easier to build, test, and review.

## 3. Why This Matters

The capstone becomes harder to finish when the main parts and flows are unclear.

## 4. Historical or Origin Context

Architecture planning became essential as engineering projects grew beyond single-feature prototypes.

## 5. Professional Context

Architecture planning matters in systems engineering, embedded design, and product prototyping.

## 6. Core Vocabulary

- architecture
- subsystem
- interface
- dependency
- integration path

## 7. Beginner-Friendly Explanation

The architecture answers what the capstone is made of and how the parts work together.

## 8. Engineering-Level Explanation

Architecture planning helps the intern decide how the MVP should be assembled and what dependencies matter most.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
List parts -> Define dependencies -> Define interfaces -> Draw architecture -> Integrate deliberately
```

## 10. Line-by-Line or Part-by-Part Explanation

`dependency` is what a part needs before it can function correctly.

`integration path` is the order in which parts are combined.

## 11. Guided Examples

A capstone may combine sensing, decision logic, output control, and optional connectivity.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain what the architecture diagram needs to show.

#### B. Technical Exercise

List the capstone subsystems.

#### C. Engineering Interpretation

Explain which dependency is most likely to create integration risk.

#### D. Evidence to Save

Save the note in `docs/architecture_notes.md`.

## 13. Apply This Session to the Weekly Lab

Create the capstone architecture notes and diagram before the late-stage build push.

## 14. Required Evidence

- `docs/architecture_notes.md`
- `diagrams/architecture_diagram.png`

## 15. Validation Checklist

- Are the main parts documented?
- Are dependencies visible?
- Is the integration path understandable?

## 16. Common Mistakes

- Leaving the architecture implied.
- Building without a documented integration path.

## 17. Consequences of Misuse or Misunderstanding

Weak architecture planning makes late-stage prototype changes harder and review harder.

## 18. Mentor or Self-Review Questions

1. What are the main capstone subsystems?
2. What dependency matters most?
3. What would break first if the architecture assumption is wrong?

## 19. Reflection Prompt

What became clearer once you described the capstone as an architecture instead of only a feature list?

## 20. Interview Explanation

> In Week 09, I used architecture planning to keep the capstone structured and to make the prototype easier to build and review.

## 21. Completion Criteria

This session is complete when the capstone architecture and integration path are documented clearly.

## 22. Closing Mentor Note

Architecture clarity protects the build when time pressure rises.