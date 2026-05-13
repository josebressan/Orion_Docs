# Session 04 - Safe Startup States and Input-Driven Control

## 1. Session Mission

Learn how to define a safe startup condition and connect actuator behavior to a deliberate input path.

## 2. What This Concept Means

The startup state is the condition the actuator enters before normal commands begin.

## 3. Why This Matters

Unexpected motion at startup is confusing at best and unsafe at worst.

## 4. Historical or Origin Context

As automated systems became more capable, safe startup behavior became a standard expectation instead of an optional improvement.

## 5. Professional Context

Safe startup matters in robotics, automation, manufacturing tools, and consumer devices.

## 6. Core Vocabulary

- startup state
- input-driven control
- initialization
- safe position
- stop state

## 7. Beginner-Friendly Explanation

The actuator should begin in a known, controlled condition before responding to normal inputs.

## 8. Engineering-Level Explanation

The engineer should define what the actuator does immediately after power-up and why that behavior is safe.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Define safe state -> Initialize output -> Read input -> Apply control logic -> Print state
```

## 10. Line-by-Line or Part-by-Part Explanation

`safe state` means the actuator is in a controlled condition at startup.

`input-driven control` means motion changes because an input changes.

## 11. Guided Examples

A servo may begin at a neutral angle.

A DC motor system may begin in STOPPED.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain what a safe startup state is.

#### B. Technical Exercise

Define the startup state for your project.

#### C. Engineering Interpretation

Explain why that choice is safe.

#### D. Evidence to Save

Save the note in `docs/control_logic_notes.md`.

## 13. Apply This Session to the Weekly Lab

Define the startup state before testing the full control path.

## 14. Required Evidence

- `docs/control_logic_notes.md`
- `evidence/serial_diagnostics_capture.md`

## 15. Validation Checklist

- Is the startup state documented?
- Is the input path documented?
- Can the intern explain why the startup behavior is safe?

## 16. Common Mistakes

- Allowing immediate uncontrolled motion.
- Leaving the startup state undocumented.

## 17. Consequences of Misuse or Misunderstanding

Poor startup logic creates unnecessary risk and undermines trust in the system.

## 18. Mentor or Self-Review Questions

1. What is the startup state?
2. What input controls motion?
3. Why is the initial condition safe?

## 19. Reflection Prompt

What changed once you started thinking about the first second after power-up as part of the design?

## 20. Interview Explanation

> In Week 05, I designed the actuator to begin in a safe startup state before normal input-driven control began.

## 21. Completion Criteria

This session is complete when the startup behavior and input path are defined clearly.

## 22. Closing Mentor Note

A safe startup is not a detail. It is part of the engineering requirement.