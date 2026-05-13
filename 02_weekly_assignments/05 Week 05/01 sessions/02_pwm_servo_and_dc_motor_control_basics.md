# Session 02 - PWM, Servo, and DC Motor Control Basics

## 1. Session Mission

Learn the basic control paths for servo and DC motor systems and explain what PWM does at a beginner engineering level.

## 2. What This Concept Means

PWM is a timing-based control method that can influence actuator behavior.

## 3. Why This Matters

Without understanding the command path, motion control becomes trial-and-error.

## 4. Historical or Origin Context

PWM became widely used because it lets digital systems create adjustable behavior with simple electrical switching patterns.

## 5. Professional Context

PWM is common in motor control, LED control, and embedded actuator systems.

## 6. Core Vocabulary

- PWM
- duty cycle
- servo signal
- speed control
- position control

## 7. Beginner-Friendly Explanation

PWM changes how long the signal is on versus off across a repeating cycle.

## 8. Engineering-Level Explanation

PWM may affect speed, power delivery, or command interpretation depending on the actuator type and driver path.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Identify actuator type -> Identify command method -> Identify expected response -> Test minimum, middle, and maximum behavior
```

## 10. Line-by-Line or Part-by-Part Explanation

`servo signal` usually targets position.

`DC motor control` often targets direction and speed through a driver.

## 11. Guided Examples

A servo may use angle-style commands.

A DC motor system may need driver logic for forward, reverse, and stop.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain PWM in simple terms.

#### B. Technical Exercise

List the planned control states.

#### C. Engineering Interpretation

Explain what the actuator should do at each state.

#### D. Evidence to Save

Save the note in `docs/control_logic_notes.md`.

## 13. Apply This Session to the Weekly Lab

Use the chosen control method to define at least three states for the actuator.

## 14. Required Evidence

- `docs/control_logic_notes.md`
- `docs/motion_state_table.md`

## 15. Validation Checklist

- Is the actuator control method documented?
- Are the planned states understandable?

## 16. Common Mistakes

- Using PWM language without understanding the response.
- Mixing servo logic and DC motor logic carelessly.

## 17. Consequences of Misuse or Misunderstanding

Weak control-path understanding makes debugging and explanation much harder.

## 18. Mentor or Self-Review Questions

1. What does PWM do here?
2. What are the three control states?
3. How should the actuator respond?

## 19. Reflection Prompt

What part of actuator control became clearer once you described it as a signal path instead of only a code command?

## 20. Interview Explanation

> In Week 05, I learned to connect the control signal to the expected physical response and document that relationship clearly.

## 21. Completion Criteria

This session is complete when the actuator type, signal method, and three planned states are documented clearly.

## 22. Closing Mentor Note

Good actuator control starts with a clear mental model of the signal path.