# Session 05 — Libraries, Startup Diagnostics, and Labeled Status

## 1. Session Mission

Learn how to use a library responsibly, build useful startup diagnostics, and print device status in a way another engineer can follow.

## 2. What This Concept Means

Libraries help the intern use hardware more efficiently, but they do not replace understanding.

Startup diagnostics make the initialization path visible, and labeled status output makes the device behavior explainable.

## 3. Why This Matters

If a device does not initialize correctly, the first useful information often comes from the startup output.

Silent failure wastes time because the engineer cannot tell whether the code reached initialization, failed detection, or never progressed beyond setup.

## 4. Historical or Origin Context

Device libraries became popular because they reduce repeated low-level coding, but embedded teams still rely on their own diagnostics because the library alone rarely tells the whole bring-up story.

## 5. Professional Context

Engineers use startup diagnostics to make invisible initialization steps visible.

| Field | Example of startup diagnostics use |
|---|---|
| Embedded bring-up | Print whether the device was detected, initialized, and ready. |
| Test engineering | Confirm each step of the startup sequence before running formal tests. |
| Robotics | Show whether sensors, displays, and controllers were ready before behavior begins. |
| Product debugging | Distinguish between power, bus, and application-level failures early in startup. |
| Lab validation | Capture logs that prove exactly where the sequence failed or succeeded. |

## 6. Core Vocabulary

- `library` — Reusable code that helps communicate with a device.
- `initialization` — The first setup process needed to prepare a device for use.
- `startup diagnostics` — Output printed during boot or initialization.
- `ready state` — The state in which the device is successfully initialized and usable.
- `error state` — A visible indication that startup or communication failed.

## 7. Beginner-Friendly Explanation

The library gives the project useful functions, but the intern still needs to show what happened when the system started.

Good startup messages answer questions such as:

1. did the system begin?
2. was the module found?
3. is the module ready?
4. if not, what state did the code reach?

## 8. Engineering-Level Explanation

The startup path should be observable.

That means the code should announce key steps and outcomes so the reviewer can distinguish between initialization success, initialization failure, and later runtime behavior.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

Use this startup diagnostics workflow:

```text
Announce system start → Attempt device initialization → Report detected or not detected → Report ready or error state → Continue to runtime diagnostics
```

## 10. Line-by-Line or Part-by-Part Explanation

`system start`  
Shows that setup has begun.

`attempt initialization`  
Shows where the device check happens.

`report detected or not detected`  
Shows whether the device responded.

`report ready or error state`  
Shows whether the system is safe to continue.

## 11. Guided Examples

### Example 1 — Useful Startup Messages

```text
System start
Initializing I2C bus...
Checking device at expected address...
Device detected
System ready
```

### Example 2 — Labeled Runtime Status

```text
Temp: 24.8 C | Device: READY | Status LED: ON
```

### Example 3 — Anti-Pattern: Silent Initialization Failure

Weak pattern:

```text
The code attempts initialization, but nothing is printed until the data read fails later.
```

Stronger pattern:

```text
The startup sequence prints each major step so the reviewer can tell whether initialization, detection, or runtime reading caused the failure.
```

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Explain what a library does in this project.

#### B. Technical Exercise

Document the library name and the example or source you used to begin.

#### C. Engineering Interpretation

Explain why the library is a tool and not a substitute for understanding the interface.

#### D. Evidence to Save

Save the note in:

```text
docs/library_setup_notes.md
```

### Level 2 — Intermediate

#### A. Concept Check

Explain what startup diagnostics should prove.

#### B. Technical Exercise

Write the intended startup message sequence.

#### C. Engineering Interpretation

Explain how those messages would shorten debugging time.

#### D. Evidence to Save

Save the message plan in:

```text
evidence/serial_diagnostics_capture.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain the difference between startup diagnostics and runtime diagnostics.

#### B. Technical Exercise

Create both a startup message and a runtime labeled status message.

#### C. Engineering Interpretation

Explain which message is most useful if the device never reaches ready state.

#### D. Evidence to Save

Save the proof in:

```text
evidence/serial_diagnostics_capture.md
```

### Level 4 — Expert

#### A. Concept Check

Explain why a silent failure is weak engineering communication.

#### B. Technical Exercise

Design an error-state message for the case where the device is not detected.

#### C. Engineering Interpretation

Explain why the error-state message improves trust in the project even if the module fails.

#### D. Evidence to Save

Save the error-state design in:

```text
docs/debugging_notes.md
weekly_report.md
```

## 13. Apply This Session to the Weekly Lab

Use the selected library responsibly by documenting it, then design startup diagnostics that make device detection visible and easy to interpret.

## 14. Required Evidence

Save the library and diagnostics proof in:

- `docs/library_setup_notes.md`
- `evidence/serial_diagnostics_capture.md`

## 15. Validation Checklist

- Is the library documented?
- Does the startup output show the initialization path?
- Does the output distinguish ready from error state?
- Can the intern explain what the diagnostics prove?

## 16. Common Mistakes

- Treating the library like a black box.
- Printing no startup diagnostics.
- Printing unlabeled values with no context.
- Waiting until failure happens before deciding what should have been logged.

## 17. Consequences of Misuse or Misunderstanding

Weak diagnostic design makes failures harder to isolate and makes the project look less intentional, even when the device eventually works.

## 18. Mentor or Self-Review Questions

1. What library did you use?
2. What does the startup output show?
3. How would the output look if the device was missing?
4. Why is labeled status output better than unlabeled raw values?

## 19. Reflection Prompt

What did the startup messages reveal that you would not have known from the final output alone?

## 20. Interview Explanation

> In Week 03, I used startup diagnostics to make the device initialization path visible, which made the interface bring-up easier to verify and easier to explain during review.

## 21. Completion Criteria

This session is complete when the intern documents the library, creates readable startup diagnostics, and explains how the output distinguishes success from failure.

## 22. Closing Mentor Note

The system should tell you what it is doing.

If the startup path is invisible, debugging becomes much harder than it needs to be.