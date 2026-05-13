# Session 03 - Power Awareness, Common Ground, and Motor Safety

## 1. Session Mission

Learn how to document power assumptions and avoid common actuator wiring mistakes.

## 2. What This Concept Means

Actuator systems often need more power awareness than sensor systems.

## 3. Why This Matters

Wrong power assumptions can cause resets, noise, overheating, or unstable motion.

## 4. Historical or Origin Context

As motorized systems became more common, engineers had to separate command logic from power delivery more carefully.

## 5. Professional Context

Power planning matters in robotics, controls, embedded hardware bring-up, and industrial devices.

## 6. Core Vocabulary

- common ground
- power separation
- current limit
- external supply
- safety assumption

## 7. Beginner-Friendly Explanation

Actuators often need more current than a microcontroller pin should provide directly.

## 8. Engineering-Level Explanation

The system must account for voltage, current demand, startup behavior, and whether a driver or separate supply is required.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Identify actuator power need -> Check controller limits -> Define common ground -> Document safe wiring -> Verify before motion
```

## 10. Line-by-Line or Part-by-Part Explanation

`common ground` helps control signals reference the same system ground.

`external supply` may be needed when the actuator demand exceeds what the board should provide.

## 11. Guided Examples

Servos may jitter if the supply is weak.

DC motors often require a driver and separate power path.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain what common ground means.

#### B. Technical Exercise

Write the power source plan.

#### C. Engineering Interpretation

Explain why powering a motor directly from a pin is weak practice.

#### D. Evidence to Save

Save the note in `docs/power_notes.md`.

## 13. Apply This Session to the Weekly Lab

Document the full power path before the first motion test.

## 14. Required Evidence

- `docs/power_notes.md`
- `docs/safety_limit_notes.md`

## 15. Validation Checklist

- Is the power path documented?
- Is the common ground assumption explained?
- Are any safety notes recorded?

## 16. Common Mistakes

- Ignoring actuator current demand.
- Forgetting to document the power path.

## 17. Consequences of Misuse or Misunderstanding

Poor power planning produces unstable motion and weak engineering discipline.

## 18. Mentor or Self-Review Questions

1. What powers the actuator?
2. Does the system use common ground?
3. What safety assumption matters most?

## 19. Reflection Prompt

What changed in your thinking once you treated the power path as part of the design instead of a wiring detail?

## 20. Interview Explanation

> In Week 05, I documented the power path and safety assumptions because motion control only matters when the electrical setup is safe and stable.

## 21. Completion Criteria

This session is complete when the power setup and safety assumptions are documented clearly.

## 22. Closing Mentor Note

Motion control is not only a code problem. It is always a power problem too.