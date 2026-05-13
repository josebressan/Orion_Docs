# Session 01 - Requirements and Testable Statements

## 1. Session Mission

Learn how to write clear, testable requirements instead of vague goals.

## 2. What This Concept Means

Requirements define what a system must do in a way that can be reviewed and tested.

## 3. Why This Matters

If a requirement is vague, the reviewer cannot tell whether the system met it.

## 4. Historical or Origin Context

Systems engineering became stronger when teams shifted from informal hopes to explicit, reviewable requirements.

## 5. Professional Context

Requirements matter in product development, test engineering, controls, embedded systems, and design reviews.

## 6. Core Vocabulary

- requirement
- testable
- verification
- scope
- acceptance

## 7. Beginner-Friendly Explanation

A requirement should describe what the system must do, not what you hope it might do.

## 8. Engineering-Level Explanation

Requirements should be specific enough that a reviewer can map them to tests or evidence.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Identify function -> Write clear statement -> Add ID -> Check testability
```

## 10. Line-by-Line or Part-by-Part Explanation

`ID` helps tracking.

`testable` means evidence can prove success or failure.

## 11. Guided Examples

Weak: the system should work well.

Stronger: the system must display the sensor reading outside the microcontroller at least once every 5 seconds.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain what makes a requirement testable.

#### B. Technical Exercise

Write three candidate requirements.

#### C. Engineering Interpretation

Explain which one is weakest and why.

#### D. Evidence to Save

Save the note in `docs/requirements.md`.

## 13. Apply This Session to the Weekly Lab

Write at least eight requirements for the selected project.

## 14. Required Evidence

- `docs/requirements.md`

## 15. Validation Checklist

- Are the requirements specific?
- Are IDs present?
- Can each requirement be tested?

## 16. Common Mistakes

- Writing goals instead of requirements.
- Leaving success criteria implied.

## 17. Consequences of Misuse or Misunderstanding

Weak requirements make the design review and test plan less credible.

## 18. Mentor or Self-Review Questions

1. Which requirement is most important?
2. Which requirement is hardest to test?
3. Which requirement is too vague and needs revision?

## 19. Reflection Prompt

How did your understanding of the selected project change once you had to define what it must do explicitly?

## 20. Interview Explanation

> In Week 07, I learned to turn a working project into a reviewable engineering system by expressing its behavior as testable requirements.

## 21. Completion Criteria

This session is complete when at least eight clear requirements exist and each one can be tested or evidenced.

## 22. Closing Mentor Note

Requirements are where technical clarity begins.