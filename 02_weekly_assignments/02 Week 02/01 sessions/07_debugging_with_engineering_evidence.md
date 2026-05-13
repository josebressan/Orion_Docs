# Session 07 — Debugging with Engineering Evidence

## 1. Session Mission

Learn to debug the system using a structured reasoning chain instead of random code changes.

## 2. What This Concept Means

Debugging is the process of finding the reason for incorrect behavior and confirming the fix with evidence.

## 3. Why This Matters

If the intern changes many things at once, the real cause of the problem stays unclear.

Structured debugging makes the fix explainable and repeatable.

## 4. Historical or Origin Context

Engineering troubleshooting has always depended on observation and controlled tests.

The same principle applies in firmware: isolate the issue, test one idea at a time, and confirm the result.

## 5. Professional Context

Engineers debug in every technical field where measurements, logic, or interfaces can fail in ways that are not obvious at first glance.

| Field | Example of engineering debugging |
|---|---|
| Embedded systems | Trace whether the problem comes from wiring, initialization, logic, or communication settings. |
| Test engineering | Isolate whether a failing test result reflects the product, the fixture, or the measurement method. |
| Controls commissioning | Check whether a bad response comes from incorrect thresholds, sensor inputs, or actuator commands. |
| Robotics | Separate mechanical, electrical, and firmware causes before changing the design. |
| Validation labs | Record what failed, what changed, and what evidence proved the fix so the result can be trusted later. |

The quality of the debugging process often matters as much as the fix itself.

## 6. Core Vocabulary

- `problem` — The behavior that is wrong or unexpected.
- `observation` — What was actually seen.
- `hypothesis` — A possible explanation.
- `test` — A controlled action used to check the hypothesis.
- `result` — What happened after the test.
- `fix` — The change that resolved the issue.
- `lesson learned` — What should be remembered next time.

## 7. Beginner-Friendly Explanation

Debugging is not guessing.

It is noticing something wrong, forming one reasonable explanation, testing it, and then checking whether the result supports that explanation.

## 8. Engineering-Level Explanation

The debugging chain for ORION should be:

```text
Problem → Observation → Hypothesis → Test → Result → Fix → Lesson Learned
```

This makes the reasoning visible and prevents random uncontrolled edits.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

Use this debugging template:

```text
Problem:
Observation:
Hypothesis:
Test:
Result:
Fix:
Lesson Learned:
Evidence:
```

## 10. Line-by-Line or Part-by-Part Explanation

`Problem`  
What is wrong?

`Observation`  
What exactly did you see?

`Hypothesis`  
What do you think caused it?

`Test`  
What one change or check will confirm or reject that idea?

`Result`  
What happened?

`Fix`  
What change resolved the issue?

`Lesson Learned`  
What will you do differently next time?

## 11. Guided Examples

### Example 1 — Unreadable Serial Output

Example bug: unreadable serial output.

- Problem: serial text looks corrupted.
- Observation: random characters appear in the Serial Monitor.
- Hypothesis: baud rate mismatch.
- Test: set the Serial Monitor to 9600.
- Result: output becomes readable.
- Fix: match the monitor to `Serial.begin(9600)`.
- Lesson learned: communication settings are part of system verification.

### Example 2 — Button Logic Appears Inverted

Example bug: button logic appears inverted.

- Problem: button reports PRESSED when untouched.
- Observation: the value flips opposite to expectation.
- Hypothesis: `INPUT_PULLUP` logic is being interpreted incorrectly.
- Test: compare the raw logic state when pressed and released.
- Result: pressed maps to LOW.
- Fix: change the interpretation logic.
- Lesson learned: wiring choice changes software meaning.

### Example 3 — Anti-Pattern: Change Everything at Once

Weak debugging pattern:

```text
Change the baud rate, move the wire, rename variables, and adjust thresholds all at once.
```

Stronger debugging pattern:

```text
Choose one likely cause, run one targeted test, observe the result, and then decide the next step.
```

The stronger pattern makes the reasoning trustworthy and the fix explainable.

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Explain the difference between a problem and an observation.

#### B. Technical Exercise

Document one problem and one observation.

#### C. Engineering Interpretation

Explain why the observation should be specific instead of vague.

#### D. Evidence to Save

Save the first record in:

```text
docs/debugging_notes.md
```

### Level 2 — Intermediate

#### A. Concept Check

Explain what makes a hypothesis reasonable.

#### B. Technical Exercise

Write one hypothesis and one test.

#### C. Engineering Interpretation

Explain why the test should focus on one likely cause.

#### D. Evidence to Save

Save the updated record in:

```text
docs/debugging_notes.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain why the full debugging chain matters more than only the final fix.

#### B. Technical Exercise

Record the full chain from problem to lesson learned.

#### C. Engineering Interpretation

Explain how the chain would help another reviewer trust your conclusion.

#### D. Evidence to Save

Save the full chain in:

```text
docs/debugging_notes.md
evidence/serial_monitor_output_capture.md
```

### Level 4 — Expert

#### A. Concept Check

Explain why changing many things at once is a weak debugging method.

#### B. Technical Exercise

Explain why the chosen test was better than changing multiple things at once.

#### C. Engineering Interpretation

Explain how the chosen test improved confidence in the fix.

#### D. Evidence to Save

Save the explanation in:

```text
docs/debugging_notes.md
weekly_report.md
```

## 13. Apply This Session to the Weekly Lab

Document at least one real or intentional debugging case during the Serial Sensor Console lab.

## 14. Required Evidence

Save the debugging proof in:

- `docs/debugging_notes.md`
- `evidence/serial_monitor_output_capture.md`

## 15. Validation Checklist

- Is there a clearly named problem?
- Is the observation specific?
- Was only one key test used to check the hypothesis?
- Does the evidence show the fix worked?

## 16. Common Mistakes

- Changing multiple variables at once.
- Writing vague observations such as "it didn't work".
- Declaring a fix without showing evidence.
- Skipping the lesson learned.

## 17. Consequences of Misuse or Misunderstanding

Weak debugging records make the work look accidental rather than intentional.

That lowers confidence in both the technical result and the intern's engineering judgment.

## 18. Mentor or Self-Review Questions

1. What exactly failed?
2. What observation changed your understanding?
3. Why was your test a good test?
4. What evidence proves the fix?

## 19. Reflection Prompt

How did your debugging process change once you forced yourself to write the hypothesis before changing the code or wiring?

## 20. Interview Explanation

> I documented debugging as a reasoning process, not just a fix, so I could explain the problem, the evidence I observed, the hypothesis I tested, and what confirmed the solution.

## 21. Completion Criteria

This session is complete when the intern records one full debugging chain with evidence and can explain why the chosen test was appropriate.

## 22. Closing Mentor Note

Professional debugging is not about appearing fast.

It is about being clear enough that another engineer can trust your reasoning.