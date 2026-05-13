# Session 01 - Actuators, Motion, and Control Signals

## 1. Session Mission

Understand what an actuator does and why motion systems behave differently from sensing systems.

## 2. What This Concept Means

Actuators convert electrical commands into physical action.

## 3. Why This Matters

Actuators can move, rotate, or create force, so they require more attention to safety and power than simple sensor-only systems.

## 4. Historical or Origin Context

Control systems became more useful when electrical commands could create repeatable mechanical motion.

## 5. Professional Context

Actuators appear in robotics, automation, test fixtures, and mechatronics systems.

## 6. Core Vocabulary

- actuator
- command signal
- motion state
- output
- control path

## 7. Beginner-Friendly Explanation

A sensor reads the world. An actuator changes the world.

## 8. Engineering-Level Explanation

Actuators respond to electrical commands, but the control path must also account for power, limits, and safe startup behavior.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Choose actuator -> Understand signal path -> Understand power needs -> Define safe state -> Command motion
```

## 10. Line-by-Line or Part-by-Part Explanation

`actuator` means the device that creates motion.

`signal path` means how the controller tells the actuator what to do.

`safe state` means the condition the system should begin in.

## 11. Guided Examples

A servo moves to commanded positions.

A DC motor spins continuously and often needs a motor driver.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain the difference between a sensor and an actuator.

#### B. Technical Exercise

Name the actuator selected for Week 05.

#### C. Engineering Interpretation

Explain what physical motion the actuator creates.

#### D. Evidence to Save

Save the note in `README.md`.

## 13. Apply This Session to the Weekly Lab

Choose the actuator path and define what motion will be controlled.

## 14. Required Evidence

- `README.md`
- `docs/control_logic_notes.md`

## 15. Validation Checklist

- Is the actuator identified clearly?
- Is the motion goal explained?

## 16. Common Mistakes

- Treating an actuator like a passive output.
- Ignoring motion risk during planning.

## 17. Consequences of Misuse or Misunderstanding

Weak actuator reasoning leads to confusing behavior, poor safety, and poor documentation.

## 18. Mentor or Self-Review Questions

1. What actuator did you choose?
2. What motion does it create?
3. Why is it not just another output pin?

## 19. Reflection Prompt

What changes once the project moves from reading signals to creating motion?

## 20. Interview Explanation

> In Week 05, I learned to treat motion as a controlled engineering output, not only as a visual effect.

## 21. Completion Criteria

This session is complete when the actuator and motion goal are documented clearly.

## 22. Closing Mentor Note

Motion adds consequence. That is why actuator projects need stronger planning.