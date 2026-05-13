# Session 09 — Ohm’s Law and Resistor Selection

> ORION rule: do not treat this as a definition-only topic. Learn it, practice it, apply it, validate it, document it, and explain it like an intern.

---

## 1. Session Mission

The mission of this session is to teach the intern how to use Ohm's Law to make a safe, explainable resistor choice for an LED circuit instead of selecting a resistor by guessing.

In Week 01, this is one of the most important reasoning steps because the resistor choice directly affects current, brightness, safety, and the credibility of the design explanation.

---

## 2. What This Concept Means

Ohm's Law describes the relationship between voltage, current, and resistance:

```text
V = I × R
```

Where:

- `V` is voltage in volts
- `I` is current in amperes
- `R` is resistance in ohms

Common rearranged forms are:

```text
I = V / R
R = V / I
```

For a simple LED circuit, the practical design formula becomes:

```text
R = (Vsupply - Vled) / Iled
```

---

## 3. Why This Matters

Ohm's Law allows the intern to:

- select a resistor value deliberately
- estimate current before building
- protect the LED and the microcontroller pin
- explain why one resistor value is safer than another
- compare expected behavior with measured behavior

Without this reasoning, resistor choice becomes guesswork.

---

## 4. Historical or Origin Context

Ohm's Law is named after Georg Simon Ohm, a German physicist whose work in the 1820s helped describe the relationship between voltage, current, and resistance.

The important lesson is not only historical. Ohm was not memorizing a formula for school. He was describing what repeated physical experiments showed.

Engineering formulas are compact descriptions of real behavior.

---

## 5. Professional Context

Ohm's Law is used constantly in electrical and embedded engineering.

| Area | Example Use |
|---|---|
| Embedded systems | Selecting safe LED resistors and checking GPIO loading |
| Robotics | Estimating current in sensors and indicator circuits |
| Electronics labs | Predicting current before powering a circuit |
| Board bring-up | Explaining voltage drops and expected current paths |
| Troubleshooting | Comparing calculated and measured values |

In Week 01, the resistor calculation is simple, but the reasoning habit is professional.

---

## 6. Core Vocabulary

| Term | Meaning | Week 01 Example |
|---|---|---|
| Voltage | Electrical potential difference between two points. | Arduino output near 5V |
| Current | Flow of electric charge. | LED current in amperes |
| Resistance | Opposition to current flow. | 220 ohm or 330 ohm resistor |
| Ohm | Unit of resistance. | `330Ω` |
| Forward voltage | Voltage drop across an LED while conducting. | About 2V for many red LEDs |
| Current limiting | Controlling current so components stay in a safe range. | Resistor in series with LED |
| Supply voltage | Voltage provided by the source. | Arduino digital output |
| Target current | Desired current chosen for safe operation. | 10mA |
| Common resistor value | Standard value that is easy to buy and use. | 330 ohms |

---

## 7. Beginner-Friendly Explanation

Think of the resistor as the part that keeps too much current from rushing through the LED.

The LED uses some of the supply voltage. The resistor takes the remaining voltage and controls how much current can flow.

If the resistor is too small, current can become too high.

If the resistor is too large, the LED may become very dim.

The goal is not maximum brightness. The goal is a safe and explainable design.

---

## 8. Engineering-Level Explanation

In a simple series LED circuit, the supply voltage is distributed across the LED and the resistor.

The LED forward voltage is estimated first. The remaining voltage appears across the resistor.

Using Ohm's Law, the resistor is chosen so the resulting current stays in a safe and useful range.

For Week 01, the reasoning pattern is:

1. estimate `Vsupply`
2. estimate `Vled`
3. choose a target `Iled`
4. calculate `R`
5. choose the next safe common resistor value
6. verify the result through behavior and, when possible, measurement

---

## 9. Core Formula, Rule, or Workflow

Core formulas:

```text
V = I × R
I = V / R
R = V / I
```

Practical Week 01 LED resistor formula:

```text
R = (Vsupply - Vled) / Iled
```

Use this workflow:

```text
Estimate supply voltage → Estimate LED forward voltage → Choose target current → Calculate resistor value → Round up to a safe common value → Document the reasoning
```

---

## 10. Line-by-Line or Part-by-Part Explanation

Consider this example:

```text
Vsupply = 5V
Vled = 2V
Iled = 10mA = 0.010A

R = (5V - 2V) / 0.010A
R = 3V / 0.010A
R = 300Ω
Nearest common value = 330Ω
```

Part-by-part meaning:

| Part | Meaning |
|---|---|
| `Vsupply = 5V` | Approximate Arduino output voltage |
| `Vled = 2V` | Estimated red LED forward voltage |
| `Iled = 0.010A` | Target current of 10mA converted to amperes |
| `5V - 2V` | Voltage remaining for the resistor |
| `3V / 0.010A` | Ohm's Law used to find resistance |
| `300Ω` | Calculated ideal resistance |
| `330Ω` | Safe common resistor choice |

Why choose 330 ohms instead of 300 ohms?

Because common resistor values are standardized, and rounding upward is usually a safer first choice for an LED lab.

---

## 11. Guided Examples

### Example 1 — Red LED Baseline

```text
Vsupply = 5V
Vled = 2.0V
Iled = 10mA = 0.010A

R = (5V - 2V) / 0.010A
R = 300Ω
Choose 330Ω
```

### Example 2 — Compare Common Values

For a red LED with about 2V forward voltage:

| Resistor | Approximate Current |
|---:|---:|
| 220Ω | about 13.6mA |
| 330Ω | about 9.1mA |
| 1000Ω | about 3.0mA |

This shows why 330 ohms is often a balanced Week 01 choice: visible enough, safer than 220 ohms, and stronger than 1000 ohms for a beginner lab.

### Example 3 — Different LED Color

```text
Vsupply = 5V
Vled = 3.0V
Iled = 10mA = 0.010A

R = (5V - 3V) / 0.010A
R = 200Ω
Choose 220Ω or 330Ω depending on brightness and safety preference
```

---

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Explain what each symbol means in `V = I × R`.

#### B. Technical Exercise

Calculate the resistor value for:

```text
Vsupply = 5V
Vled = 2V
Iled = 10mA
```

#### C. Engineering Interpretation

Explain why the resistor is needed.

#### D. Evidence to Save

Save the calculation in:

```text
docs/ohms_law_resistor_calculation.md
```

### Level 2 — Intermediate

#### A. Concept Check

Explain why `10mA` must be converted to `0.010A`.

#### B. Technical Exercise

Calculate resistor values for:

| LED Color | Estimated Forward Voltage | Target Current |
|---|---:|---:|
| Red | 2.0V | 10mA |
| Green | 2.2V | 10mA |
| Blue | 3.0V | 10mA |

#### C. Engineering Interpretation

Select the nearest common resistor value for each and explain the choice.

#### D. Evidence to Save

Save the table in:

```text
docs/ohms_law_resistor_calculation.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain why a smaller resistor usually creates higher current.

#### B. Technical Exercise

Compare current for a red LED using 220 ohms, 330 ohms, and 1000 ohms.

#### C. Engineering Interpretation

Explain which is brightest, which is safest, and which you would choose for this lab.

#### D. Evidence to Save

Save the comparison in:

```text
docs/ohms_law_resistor_calculation.md
weekly_report.md
```

### Level 4 — Expert

#### A. Concept Check

Explain why the calculated answer and the selected real resistor value are not always identical.

#### B. Technical Exercise

For a too-bright or too-dim LED, calculate current using two different resistor values and compare that reasoning with the measured or observed behavior.

#### C. Engineering Interpretation

Recommend a final resistor and defend the choice using safety, visibility, and available common resistor values.

#### D. Evidence to Save

Save the defense in:

```text
docs/ohms_law_resistor_calculation.md
test_logs/measurement_table.md
```

---

## 13. Apply This Session to the Weekly Lab

Apply this session to the LED Status Controller by doing the following:

1. estimate the forward voltage of the LED being used
2. choose a target current for a safe indicator circuit
3. calculate the resistor value before wiring the LED
4. select a real resistor value from the parts available
5. explain why that final value was chosen

---

## 14. Required Evidence

Save evidence in these exact files:

```text
docs/ohms_law_resistor_calculation.md
docs/component_notes.md
test_logs/measurement_table.md
weekly_report.md
```

What this evidence proves:

- the resistor choice was reasoned and not guessed
- the intern can connect voltage, current, and resistance mathematically
- the intern can explain why the final resistor value is appropriate for the Week 01 build

---

## 15. Validation Checklist

- [ ] The intern used the correct Ohm's Law relationship.
- [ ] Current was converted from milliamps to amps correctly.
- [ ] The LED forward voltage assumption is stated clearly.
- [ ] The final resistor choice is a common real value, not only an ideal calculation.
- [ ] The reasoning explains safety and expected behavior.

---

## 16. Common Mistakes

- Using `10` instead of `0.010` for 10mA
- Forgetting to subtract LED forward voltage from supply voltage
- Choosing a resistor only because it is available without explaining the consequence
- Treating the exact calculated resistor as the only acceptable answer
- Ignoring whether the final current is appropriate for the LED and pin

---

## 17. Consequences of Misuse or Misunderstanding

If Ohm's Law is ignored or misused:

- LEDs can become too bright or fail early
- microcontroller pins can be stressed unnecessarily
- the build may work by luck rather than reasoning
- troubleshooting becomes weaker because expected values were never established

In professional work, weak calculation discipline often becomes weak design discipline.

---

## 18. Mentor or Self-Review Questions

1. Why did you subtract LED forward voltage from the supply voltage?
2. Why must target current be converted into amperes?
3. Why did you choose the final real resistor value instead of only the calculated ideal value?
4. What would happen if the resistor were too small?
5. How does the resistor choice affect brightness and safety?

---

## 19. Reflection Prompt

Write 150 to 250 words answering these questions together:

- How did Ohm's Law change the way you chose parts for the LED circuit?
- Why is a documented resistor calculation better than saying “I used 330 ohms because that is common”?
- What engineering habit did this session build that will matter in larger projects?

---

## 20. Interview Explanation

> “I used Ohm's Law to select current-limiting resistors for my LEDs. I subtracted the LED forward voltage from the Arduino output voltage and divided the remaining voltage by the target current.”

Stronger version:

> “I treated resistor selection as a design decision, not a guess. I estimated the LED forward voltage, selected a safe target current, calculated the ideal resistance, then chose a common resistor value that kept the circuit safe and explainable.”

---

## 21. Completion Criteria

This session is complete when the intern can:

1. explain Ohm's Law in plain language and engineering language
2. calculate a resistor value for a simple LED circuit
3. convert current from milliamps to amps correctly
4. justify a final common resistor choice
5. connect the calculation to the real Week 01 lab build

---

## 22. Closing Mentor Note

This is one of the first places where the intern moves from building by imitation to building by reasoning.

When the resistor value is calculated, defended, and documented, the Week 01 circuit stops being just a blinking LED exercise and starts becoming real engineering practice.
