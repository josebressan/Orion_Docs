# Session 07 — Resistance

> ORION rule: do not treat this as a definition-only topic. Learn it, practice it, apply it, validate it, document it, and explain it like an intern.

---

## 1. Session Mission

The mission of this session is to teach the intern how resistance controls circuit behavior and why resistors are essential for safe, predictable engineering work.

In Week 01, resistance is not only a formula topic. It is the reason the LED circuit can operate safely and repeatably.

By the end of this session, the intern should be able to explain how resistance affects current, why each LED needs its own resistor, how to reason about series placement, and how to document resistor selection professionally.

---

## 2. What This Concept Means

Resistance is opposition to current flow.

It is measured in ohms.

Symbol:

```text
Ω
```

A resistor is a component designed to provide a controlled amount of resistance in a circuit.

In Week 01, the resistor is used to limit the current through each LED so that the LED and the Arduino output pin remain within safer operating conditions.

---

## 3. Why This Matters

Resistance matters because circuits must operate within limits.

Without enough resistance:

- too much current may flow
- the LED may be overstressed
- the microcontroller pin may be overloaded
- the circuit may become unsafe or unreliable

With too much resistance:

- current may be too low
- the LED may appear dim
- the visible behavior may be confusing

Resistance allows the engineer to control current instead of guessing.

---

## 4. Historical or Origin Context

The formal study of resistance is closely tied to the work of Georg Simon Ohm, whose research helped establish the relationship between voltage, current, and resistance.

As electrical engineering matured, resistance became one of the core ideas used to design circuits that behave predictably instead of dangerously.

Modern resistors may look simple, but they represent a key engineering principle: control matters.

---

## 5. Professional Context

Resistance appears everywhere in engineering work.

| Professional Use | Why Resistance Matters |
|---|---|
| LED circuits | Limits current and protects components |
| Sensor circuits | Creates stable voltage and signal behavior |
| Pull-up and pull-down networks | Prevents floating digital inputs |
| Voltage dividers | Scales voltage to a useful level |
| Power electronics | Helps with current sensing, biasing, and protection |
| PCB design | Supports predictable signal behavior |

In Week 01, resistance appears in a simple LED circuit.

The habit learned here scales into larger systems: do not connect components without understanding how current will be controlled.

---

## 6. Core Vocabulary

| Term | Meaning | Week 01 Example |
|---|---|---|
| Resistance | Opposition to current flow. | LED resistor limits current |
| Ohm | Unit of resistance. | `330Ω` |
| Resistor | Component that provides resistance. | Through-hole resistor on the breadboard |
| Current-limiting resistor | Resistor used to protect a component such as an LED. | One resistor per LED |
| Series | Components connected in a single current path. | Pin → resistor → LED → GND |
| Tolerance | Allowed variation from the nominal resistor value. | `330Ω ±5%` |
| Standard value | Common manufactured resistor value. | `220Ω`, `330Ω`, `1kΩ` |
| Voltage drop | Voltage measured across a component. | Resistor voltage drop in the LED path |

---

## 7. Beginner-Friendly Explanation

Resistance can be understood as how hard it is for charge to move through a path.

A common analogy is a narrow section of pipe that restricts water flow.

That analogy is not perfect, but it helps beginners remember an important idea:

> Resistance does not destroy electricity. It limits how much current can flow.

In the Week 01 LED circuit, the resistor acts like a control device. It keeps the current from becoming too large.

---

## 8. Engineering-Level Explanation

Resistance is one of the controlling variables in Ohm's Law:

```text
V = I × R
R = V / I
```

This means resistance sets current when the voltage difference across the resistor is known.

For the Week 01 LED circuit:

1. the Arduino output provides the supply voltage
2. the LED uses part of that voltage
3. the resistor gets the remaining voltage
4. the resistor limits the current to a more appropriate value

The resistor must be in series with the LED to control the same current flowing through the LED path.

---

## 9. Core Formula, Rule, or Workflow

Use this resistor-selection workflow:

```text
Identify the supply voltage → Estimate the LED forward voltage → Choose a target current → Calculate resistance → Select the nearest common resistor value → Verify the resistor is in series
```

Core formula:

```text
R = (Vsupply - Vled) / Iled
```

For example:

```text
Vsupply = 5V
Vled = 2V
Iled = 0.010A

R = (5V - 2V) / 0.010A
R = 3V / 0.010A
R = 300Ω
```

A `330Ω` resistor is a common practical choice.

---

## 10. Line-by-Line or Part-by-Part Explanation

Consider this path:

```text
Arduino pin 8 → resistor → LED → GND
```

Part-by-part explanation:

| Part | Role | Why It Matters |
|---|---|---|
| Arduino pin 8 | Voltage source when HIGH | Provides the electrical potential for current to flow |
| Resistor | Current-limiting component | Controls the current through the path |
| LED | Light-emitting load | Uses current to produce visible output |
| GND | Return reference and path | Completes the circuit |

Important rule:

> The resistor may be before or after the LED as long as it is in series with the LED.

What does not work:

- placing the resistor in a disconnected row
- placing it where it bypasses the LED path
- assuming physical closeness means electrical series connection

---

## 11. Guided Examples

### Example 1 — Comparing Common Values

| Resistor | Expected Effect |
|---:|---|
| 220Ω | More current, brighter LED, less conservative |
| 330Ω | Good balance for beginner work |
| 1kΩ | Lower current, dimmer LED, more conservative |

### Example 2 — Series Placement Rule

These two are electrically valid if the path remains complete:

```text
Arduino pin → resistor → LED → GND
Arduino pin → LED → resistor → GND
```

The resistor controls current in either case because the same current flows through every element in a series path.

### Example 3 — Breadboard Warning

A resistor can look visually close to an LED and still not be in the real electrical path.

This is why engineers trace the path, not only the appearance.

---

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Define resistance and identify its unit.

#### B. Technical Exercise

Find the resistor in your kit and record its labeled value.

#### C. Engineering Interpretation

Explain why the resistor is necessary in the LED circuit.

#### D. Evidence to Save

Save the note in:

```text
docs/concept_notes.md
```

### Level 2 — Intermediate

#### A. Concept Check

Explain why each LED needs its own resistor.

#### B. Technical Exercise

Compare the intended use of `220Ω`, `330Ω`, and `1kΩ` resistors for the Week 01 LED circuit.

#### C. Engineering Interpretation

Explain how resistor choice changes brightness and safety margin.

#### D. Evidence to Save

Save the comparison in:

```text
docs/ohms_law_resistor_calculation.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain what it means for a resistor to be in series with an LED.

#### B. Technical Exercise

Trace the complete path of each LED in the Week 01 breadboard circuit and confirm whether each resistor is actually in series.

#### C. Engineering Interpretation

Explain why visual placement on the breadboard can be misleading.

#### D. Evidence to Save

Save the result in:

```text
diagrams/circuit_diagram.png
evidence/breadboard_photo.jpg
```

### Level 4 — Expert

#### A. Concept Check

Explain how incorrect resistor placement can make a circuit unsafe or nonfunctional.

#### B. Technical Exercise

Diagnose a circuit where the resistor appears present but does not actually control LED current because it is placed in the wrong breadboard row.

#### C. Engineering Interpretation

Explain how you would prove the diagnosis to a mentor.

#### D. Evidence to Save

Save the troubleshooting entry in:

```text
docs/troubleshooting_notes.md
```

---

## 13. Apply This Session to the Weekly Lab

Apply resistance directly to the LED Status Controller by doing the following:

1. choose one resistor per LED
2. calculate or justify the resistor value
3. verify the resistor is in series with the LED path
4. document the resistor value in the README and diagram
5. explain the safety reason for using the resistor

The lab should not show a resistor only as a physical part. It should show why that resistor is there.

---

## 14. Required Evidence

Save evidence in these exact files:

```text
docs/ohms_law_resistor_calculation.md
README.md
diagrams/circuit_diagram.png
evidence/breadboard_photo.jpg
docs/troubleshooting_notes.md
```

What this evidence proves:

- the resistor value was selected intentionally
- the resistor appears in the documented circuit path
- the physical build matches the design intent
- troubleshooting included electrical reasoning

---

## 15. Validation Checklist

- [ ] The resistor value is identified clearly.
- [ ] Each LED has its own resistor.
- [ ] The resistor is actually in series with the LED path.
- [ ] The README and diagram show resistor values.
- [ ] The resistor choice is explained, not only listed.
- [ ] The intern can explain what would happen without the resistor.

---

## 16. Common Mistakes

- Using one resistor for multiple unrelated LED paths.
- Choosing a resistor without calculation or justification.
- Assuming a resistor works just because it is physically nearby.
- Forgetting that breadboard rows determine the real connection.
- Confusing resistance with voltage or current.

---

## 17. Consequences of Misuse or Misunderstanding

If resistance is misunderstood:

- the LED may be overdriven
- the circuit may be dim or inconsistent
- the breadboard may appear correct but fail electrically
- troubleshooting becomes guesswork instead of reasoning

The breadboard can let you be wrong with confidence if you do not trace the true current path.

---

## 18. Mentor or Self-Review Questions

1. What job does the resistor perform in the LED circuit?
2. Why does each LED need its own resistor?
3. How do you know the resistor is actually in series?
4. What would likely happen if the resistor were removed?
5. How would you explain the resistor choice to a reviewer?

---

## 19. Reflection Prompt

Write 150 to 250 words answering these questions together:

- How did your understanding of resistance move beyond “it limits current”?
- What mistake would be easiest to make on the breadboard with resistor placement?
- How would you now prove that the resistor is doing its intended job?

---

## 20. Interview Explanation

> “I used resistors to limit current through each LED and keep the circuit within safer operating conditions. I calculated the resistor value, verified the resistor was in series with the LED path, and documented the design and evidence in the repository.”

Stronger version:

> “I treated resistance as a control variable, not just a component label. I used it to manage LED current, protect the microcontroller output, and reason about why different resistor values change brightness and safety margin.”

---

## 21. Completion Criteria

This session is complete when the intern can:

1. define resistance and state its unit
2. explain why the LED circuit needs a resistor
3. justify a resistor choice using reasoning or calculation
4. verify series placement in the physical circuit
5. explain the concept professionally with evidence

---

## 22. Closing Mentor Note

Resistors are small, inexpensive, and easy to overlook.

That is exactly why they are a useful engineering lesson.

Engineering maturity often appears in whether the intern can explain why a simple component matters.
