# Session 08 — Power

> ORION rule: do not treat this as a definition-only topic. Learn it, practice it, apply it, validate it, document it, and explain it like an intern.

---

## 1. Session Mission

The mission of this session is to teach the intern how power connects electrical behavior to heat, component limits, and design safety.

In Week 01, power levels are small, but the engineering habit is important: components are not judged only by whether they function. They are judged by whether they operate within safe limits.

---

## 2. What This Concept Means

Power is the rate at which electrical energy is used, transferred, or converted.

It is measured in watts.

Symbol:

```text
W
```

In simple circuit work, power often tells you how much electrical energy is being converted into light, motion, sound, or heat.

For Week 01, the most important example is resistor power dissipation in the LED circuit.

---

## 3. Why This Matters

Power matters because every real component has limits.

If a component dissipates too much power:

- it may heat up excessively
- it may become unreliable
- it may fail
- it may create a safety problem in larger systems

In Week 01, the resistor power is small. That makes the lab safe for learning.

But the design habit is still important:

> Calculate the expected power. Compare it to the component rating. Decide whether the design is reasonable.

---

## 4. Historical or Origin Context

The unit watt is named after James Watt, whose work became closely associated with the practical understanding of energy and machines.

As engineering systems became more powerful, the ability to calculate power became essential for choosing safe components, controlling heat, and designing reliable systems.

Power is one of the concepts that connects electrical theory to real physical consequences.

---

## 5. Professional Context

Power is a daily engineering concern.

| Area | Power Concern |
|---|---|
| Embedded systems | Regulator heat, USB power limits |
| Robotics | Motor power, battery drain, thermal stress |
| Power electronics | Converter losses, switching heat |
| Consumer devices | Battery life, charging power, heat |
| Industrial systems | Load ratings, thermal margins, power budgets |

Even in simple systems, power helps engineers answer:

- Is the resistor rating appropriate?
- Is the battery being stressed?
- Is the component likely to heat up?
- Is the design efficient or wasteful?

---

## 6. Core Vocabulary

| Term | Meaning | Week 01 Example |
|---|---|---|
| Power | Rate of energy use or conversion. | Resistor dissipating energy as heat |
| Watt | Unit of power. | `0.030W` |
| Dissipation | Energy converted, often to heat. | Resistor warming under load |
| Power rating | Maximum safe power a component should handle. | `0.25W` resistor rating |
| Load | Component using energy from the circuit. | LED and resistor path |
| Thermal limit | Practical heat-related boundary. | Resistor should stay below rating |
| Efficiency | How much energy becomes useful output instead of loss. | More important in larger systems |

---

## 7. Beginner-Friendly Explanation

Power answers a practical question:

> How much energy per second is this part dealing with?

If voltage is the electrical difference and current is the flow, power tells how much electrical activity is being converted into work or heat.

In Week 01, the resistor does not only limit current. It also dissipates some energy as heat.

That heat is small in this lab, but in larger systems it can become a major design problem.

---

## 8. Engineering-Level Explanation

Power in electrical systems can be calculated with different formulas depending on what values are known:

```text
P = V × I
P = I² × R
P = V² / R
```

These formulas are equivalent when applied correctly.

Use:

- `P = V × I` when voltage across a component and current through it are known
- `P = I² × R` when current and resistance are known
- `P = V² / R` when voltage across a resistor and resistance are known

Engineers use power calculations to verify ratings and estimate thermal behavior.

---

## 9. Core Formula, Rule, or Workflow

Use this power-check workflow for Week 01:

```text
Identify the component → Identify the voltage across it or current through it → Calculate power → Compare with the component rating → Decide whether the design is reasonable
```

Example using the resistor in the LED circuit:

```text
P = V × I
P = 3V × 0.010A
P = 0.030W
```

If the resistor rating is:

```text
0.25W
```

Then the design is safely below that rating.

---

## 10. Line-by-Line or Part-by-Part Explanation

Consider this calculation:

```text
P = V × I
P = 3V × 0.010A
P = 0.030W
```

Part-by-part explanation:

| Part | Meaning | Why It Matters |
|---|---|---|
| `P` | Power | Quantity being evaluated |
| `V` | Voltage across the resistor | Energy difference driving current through the resistor |
| `I` | Current through the resistor | Flow that determines energy use rate |
| `0.030W` | Calculated dissipation | Value to compare with the resistor rating |

If the resistor is rated for `0.25W`, then `0.030W` is well below the rating.

That comparison is the real engineering decision.

---

## 11. Guided Examples

### Example 1 — Week 01 Resistor

```text
Voltage across resistor = 3V
Current = 0.010A
P = 3V × 0.010A = 0.030W
```

Interpretation:

The resistor dissipates a small amount of power, well below the rating of a common `1/4W` resistor.

### Example 2 — Comparing 10mA and 20mA

If the resistor voltage remains `3V`:

```text
At 10mA: P = 3V × 0.010A = 0.030W
At 20mA: P = 3V × 0.020A = 0.060W
```

The power doubles when the current doubles.

### Example 3 — Why This Scales

In small LED work, power may be tiny.

In motors, drivers, relays, and power converters, the same calculation can reveal why a part overheats or fails.

---

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Define power and state its unit.

#### B. Technical Exercise

Write the three basic power formulas.

#### C. Engineering Interpretation

Explain why power is different from voltage and current.

#### D. Evidence to Save

Save the note in:

```text
docs/concept_notes.md
```

### Level 2 — Intermediate

#### A. Concept Check

Explain why a resistor can become warm when current flows.

#### B. Technical Exercise

Calculate power for a resistor with `3V` across it and `10mA` through it.

#### C. Engineering Interpretation

Explain whether that value is small or large for a `0.25W` resistor.

#### D. Evidence to Save

Save the work in:

```text
docs/concept_notes.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain why power increases as current increases.

#### B. Technical Exercise

Compare resistor power for `10mA` and `20mA` current levels.

#### C. Engineering Interpretation

Explain why higher current can create greater thermal risk.

#### D. Evidence to Save

Save the comparison in:

```text
docs/ohms_law_resistor_calculation.md
```

### Level 4 — Expert

#### A. Concept Check

Explain why power ratings become much more important in motors, robotics, and higher-current systems than in a simple LED lab.

#### B. Technical Exercise

Choose a larger hypothetical load and explain how you would check whether the resistor or driver is rated appropriately.

#### C. Engineering Interpretation

Explain how ignoring power could turn a working-looking design into an unsafe one.

#### D. Evidence to Save

Save the reflection in:

```text
weekly_report.md
```

---

## 13. Apply This Session to the Weekly Lab

Apply power analysis to the LED Status Controller by doing the following:

1. calculate the resistor power dissipation
2. compare the result with the resistor rating
3. explain why the Week 01 design is comfortably below the limit
4. include the reasoning in concept notes or the weekly report

The point is not that the value is large. The point is that the intern learns to check it.

---

## 14. Required Evidence

Save evidence in these exact files:

```text
docs/concept_notes.md
docs/ohms_law_resistor_calculation.md
weekly_report.md
```

What this evidence proves:

- power formulas were used correctly
- component ratings were considered
- the intern can connect electrical math to design safety

---

## 15. Validation Checklist

- [ ] Power is defined correctly.
- [ ] The correct unit `W` is used.
- [ ] At least one Week 01 power calculation is shown.
- [ ] The power result is compared to a component rating.
- [ ] The engineering meaning of the number is explained.
- [ ] The intern can explain why power matters even in a small lab.

---

## 16. Common Mistakes

- Treating power as the same thing as voltage.
- Forgetting to convert milliamps to amps.
- Calculating a number without comparing it to the component rating.
- Thinking low-voltage circuits never need power analysis.
- Ignoring heat as an engineering consequence.

---

## 17. Consequences of Misuse or Misunderstanding

Ignoring power can lead to:

- overheated resistors
- damaged components
- melted insulation in larger systems
- poor reliability
- unsafe thermal behavior

In professional engineering, thermal behavior is not a small detail. It can be a design constraint.

---

## 18. Mentor or Self-Review Questions

1. What does power measure in a circuit?
2. Why is `P = V × I` useful in the Week 01 LED circuit?
3. How do you know whether a resistor rating is acceptable?
4. Why can a low-power lab still be useful for learning power analysis?
5. What could happen if power limits are ignored in larger systems?

---

## 19. Reflection Prompt

Write 150 to 250 words answering these questions together:

- How did the idea of power change from a formula into a design decision?
- Why is it useful to compare calculated power to a component rating instead of stopping at the math?
- What might go wrong in future projects if you ignore thermal behavior?

---

## 20. Interview Explanation

> “Power tells how much energy per second a component handles. In Week 01 I calculated the resistor power dissipation, compared it to the resistor rating, and used that comparison to explain why the circuit operated within a safe range.”

Stronger version:

> “I used power calculations to connect electrical behavior to thermal safety. Even though the Week 01 circuit was low power, I practiced the same reasoning used in larger systems: calculate dissipation, compare it to the rating, and explain the design margin.”

---

## 21. Completion Criteria

This session is complete when the intern can:

1. define power and state its unit
2. use at least one correct power formula
3. calculate resistor power in the Week 01 circuit
4. compare the result to a component rating
5. explain why that comparison matters professionally

---

## 22. Closing Mentor Note

Power calculations are one of the places where engineering moves beyond “it worked.”

The stronger question is:

> “Did it work within safe and reasonable limits?”

That is the kind of question professional engineers ask.
