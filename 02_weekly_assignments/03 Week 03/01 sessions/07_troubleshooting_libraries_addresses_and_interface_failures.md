# Session 07 — Troubleshooting Libraries, Addresses, and Interface Failures

## 1. Session Mission

Learn how to diagnose interface failures using a structured reasoning chain instead of random code and wiring changes.

## 2. What This Concept Means

Troubleshooting this week means identifying why the module failed to initialize, communicate, or report meaningful data and then proving the cause with evidence.

## 3. Why This Matters

Interface failures can come from several layers at once: voltage assumptions, pin assumptions, address assumptions, missing libraries, loose wiring, or bad startup logic.

The intern needs a disciplined way to narrow those possibilities.

## 4. Historical or Origin Context

Bring-up and integration work have always required structured troubleshooting because complex systems rarely fail in one obvious way.

The best engineers isolate the issue instead of guessing wildly.

## 5. Professional Context

Interface troubleshooting appears everywhere embedded systems meet real hardware.

| Field | Example of interface troubleshooting |
|---|---|
| Embedded bring-up | Determine whether the module failure came from power, address, pins, or code. |
| Test engineering | Separate fixture errors from product errors during validation. |
| Robotics | Identify whether bad sensor behavior comes from the device, the bus, or the interpretation logic. |
| Controls labs | Confirm whether a module failed to initialize because of configuration or physical wiring issues. |
| Product validation | Preserve the reasoning chain so another engineer can trust the diagnosis later. |

## 6. Core Vocabulary

- `failure mode` — The specific way the system fails or behaves incorrectly.
- `address issue` — A problem caused by using the wrong device address or detection assumption.
- `library issue` — A problem caused by missing, mismatched, or misused library support.
- `wiring issue` — A problem caused by wrong or unstable electrical connections.
- `reasoning chain` — The ordered debugging process used to explain the cause and the fix.

## 7. Beginner-Friendly Explanation

Debugging is not only finding a fix.

It is being able to say:

1. what went wrong
2. what you observed
3. what you thought caused it
4. what you tested
5. what proved the answer

## 8. Engineering-Level Explanation

For Week 03, the troubleshooting chain should be:

```text
Problem → Observation → Hypothesis → Test → Result → Fix → Lesson Learned
```

The failure-mode test is part of the assignment because interface behavior must be understood under both success and failure conditions.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

Use this troubleshooting order when the module is not working:

```text
Check power and ground → Check board pin assumptions → Check bus wiring → Check address or detection logic → Check library and initialization path → Re-run diagnostics
```

## 10. Line-by-Line or Part-by-Part Explanation

`Problem`  
What failed or behaved incorrectly.

`Observation`  
What the diagnostics, LED, or module actually showed.

`Hypothesis`  
The most likely cause based on the observation.

`Test`  
One targeted change or check used to confirm or reject the hypothesis.

`Result`  
What happened after the test.

`Fix`  
What change resolved the issue.

## 11. Guided Examples

### Example 1 — Wrong Address Assumption

- Problem: the diagnostics say the device was not detected.
- Observation: startup output reaches the detection step but reports failure.
- Hypothesis: the address assumption is wrong.
- Test: run an I2C scan or compare the expected address against device documentation.
- Result: the device responds at a different address.
- Fix: update the code to use the correct address.
- Lesson learned: address assumptions must be documented, not guessed.

### Example 2 — Wrong SDA or SCL Pins

- Problem: the diagnostics never show a valid device response.
- Observation: power appears correct, but the device is still not detected.
- Hypothesis: the board pin assumptions are wrong.
- Test: compare the wiring and pin map against the actual board documentation.
- Result: SDA and SCL were assigned to the wrong pins.
- Fix: correct the wiring or the software configuration.
- Lesson learned: board defaults differ and must be checked explicitly.

### Example 3 — Anti-Pattern: Changing Library, Address, and Wiring at Once

Weak pattern:

```text
Change the library, move the wires, and rewrite the detection logic all at once.
```

Stronger pattern:

```text
Choose the most likely cause, run one targeted test, record the result, and then decide the next step.
```

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Explain the difference between a problem and an observation.

#### B. Technical Exercise

Write one problem statement and one observation from a real or intentional failure-mode test.

#### C. Engineering Interpretation

Explain why the observation should be specific instead of vague.

#### D. Evidence to Save

Save the first record in:

```text
docs/debugging_notes.md
```

### Level 2 — Intermediate

#### A. Concept Check

Explain why a wrong address and a wiring problem can look similar at first.

#### B. Technical Exercise

Write one hypothesis and one targeted test.

#### C. Engineering Interpretation

Explain why the test should isolate one likely cause.

#### D. Evidence to Save

Save the record in:

```text
docs/debugging_notes.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain why a failure-mode test is part of engineering validation instead of a sign that the project failed.

#### B. Technical Exercise

Record the full troubleshooting chain from problem to lesson learned.

#### C. Engineering Interpretation

Explain how the chain would help another reviewer trust your result.

#### D. Evidence to Save

Save the full chain in:

```text
docs/debugging_notes.md
evidence/serial_diagnostics_capture.md
```

### Level 4 — Expert

#### A. Concept Check

Explain why changing several variables at once is a weak debugging method.

#### B. Technical Exercise

Describe the best order for testing the likely causes in your own Week 03 failure-mode test.

#### C. Engineering Interpretation

Explain how that order improved confidence in the final fix or conclusion.

#### D. Evidence to Save

Save the explanation in:

```text
docs/debugging_notes.md
weekly_report.md
```

## 13. Apply This Session to the Weekly Lab

Run at least one failure-mode test and document it using the full troubleshooting chain, not only the final fix.

## 14. Required Evidence

Save the troubleshooting proof in:

- `docs/debugging_notes.md`
- `evidence/serial_diagnostics_capture.md`

## 15. Validation Checklist

- Is there a clearly named interface failure?
- Is the observation specific?
- Was only one key cause tested at a time?
- Does the evidence show what changed?

## 16. Common Mistakes

- Blaming the library before checking pins or power.
- Changing address, wiring, and code all at once.
- Recording only the fix without the reasoning chain.
- Treating the failure-mode test as optional.

## 17. Consequences of Misuse or Misunderstanding

Weak troubleshooting records make the project look accidental instead of engineered, and they make future debugging much harder because the failure logic is not preserved.

## 18. Mentor or Self-Review Questions

1. What exactly failed?
2. What observation changed your understanding?
3. Which likely cause did you test first and why?
4. What evidence proves the final conclusion?

## 19. Reflection Prompt

How did your troubleshooting process change once you forced yourself to test likely causes in an intentional order?

## 20. Interview Explanation

> In Week 03, I treated interface debugging as a reasoning problem, so I documented the problem, the observation, the hypothesis, the test, the result, and the evidence that confirmed the final conclusion.

## 21. Completion Criteria

This session is complete when the intern documents one full failure-mode troubleshooting chain with evidence and can explain why the chosen test order made sense.

## 22. Closing Mentor Note

A device that fails cleanly and is documented honestly still teaches strong engineering habits.

What matters is whether the reasoning can be trusted.