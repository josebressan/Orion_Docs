# Session 04 - Test Plans, Acceptance Criteria, and Traceability

## 1. Session Mission

Learn how to connect requirements to validation work through a clear test plan and traceability matrix.

## 2. What This Concept Means

Traceability links the requirement, the test, and the evidence path.

## 3. Why This Matters

Without traceability, the package may look complete while leaving major behaviors unverified.

## 4. Historical or Origin Context

Traceability became essential as engineering systems needed stronger review and certification discipline.

## 5. Professional Context

Traceability matters in test engineering, regulated systems, product development, and review-heavy environments.

## 6. Core Vocabulary

- test plan
- acceptance criteria
- traceability
- verification
- evidence path

## 7. Beginner-Friendly Explanation

The traceability matrix answers: how does each requirement get checked?

## 8. Engineering-Level Explanation

The package should show which tests support each requirement and where the evidence lives.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Write requirement -> Plan test -> Define pass condition -> Link to evidence
```

## 10. Line-by-Line or Part-by-Part Explanation

`acceptance criteria` define what counts as passing.

`evidence path` tells the reviewer where proof can be found.

## 11. Guided Examples

A requirement about remote data display can map to a dashboard capture and a test-log entry.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain what traceability means.

#### B. Technical Exercise

Link one requirement to one test.

#### C. Engineering Interpretation

Explain why this link matters during review.

#### D. Evidence to Save

Save the note in `docs/traceability_matrix.md`.

## 13. Apply This Session to the Weekly Lab

Create the test plan and map every important requirement to a test or evidence path.

## 14. Required Evidence

- `docs/test_plan.md`
- `docs/traceability_matrix.md`

## 15. Validation Checklist

- Does every important requirement map to a test or evidence path?
- Are acceptance criteria clear?

## 16. Common Mistakes

- Writing tests without linking them to requirements.
- Leaving pass criteria vague.

## 17. Consequences of Misuse or Misunderstanding

Weak traceability makes the design review less defensible.

## 18. Mentor or Self-Review Questions

1. Which requirement has the strongest evidence path?
2. Which requirement is hardest to verify?
3. What acceptance criterion is still weak?

## 19. Reflection Prompt

What did the traceability matrix reveal about the strengths or gaps in your project evidence?

## 20. Interview Explanation

> In Week 07, I linked requirements to tests and evidence so the design package could show not only what the system should do but also how that claim was validated.

## 21. Completion Criteria

This session is complete when the test plan and traceability matrix make the validation path clear.

## 22. Closing Mentor Note

Traceability is how design claims become reviewable.