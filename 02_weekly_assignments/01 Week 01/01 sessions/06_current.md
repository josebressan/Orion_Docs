# Session 06 — Current

> ORION rule: do not treat this as a definition-only topic. Learn it, practice it, apply it, validate it, document it, and explain it like an intern.

---

## 1. Session Mission

In this session, you will learn current as a real engineering concept, not as a memorized definition.

Many beginners learn:

> “Current is the flow of electric charge.”

That is correct, but it is not enough.

An ORION intern must understand current well enough to:

- Explain what current means.
- Understand why current requires a complete circuit path.
- Convert between amps and milliamps.
- Explain why LEDs need current but must not receive too much current.
- Understand why resistors limit current.
- Estimate LED current using Ohm’s Law.
- Recognize the difference between voltage being present and current actually flowing.
- Avoid dangerous current-related mistakes.
- Document current calculations and evidence professionally.

By the end of this session, you should be able to say:

> “I designed the LED circuit to allow a controlled amount of current through each LED. I used a resistor to limit current, calculated the expected current from the resistor voltage drop, and documented why current control protects both the LED and the microcontroller pin.”

That is the level expected from an intern.

---

## 2. Why This Session Matters

Current is where circuits become real.

Voltage can exist between two points, but current is what flows through the circuit when there is a complete path.

An LED does not light simply because voltage exists somewhere nearby. It lights because current flows through it in the correct direction and within a safe range.

Current matters because components have limits.

Too little current:

- LED may be dim.
- Sensor may not operate correctly.
- Device may behave unpredictably.

Too much current:

- LED may burn out.
- Resistor may heat up.
- Microcontroller pin may be damaged.
- USB port or power source may shut down or fail.
- Wires or components may become unsafe in larger systems.

In Week 01, current teaches one of the most important engineering habits:

> Do not only make something work. Make it work safely within limits.

---

## 3. What This Concept Means

Current is the flow of electric charge through a path.

It is measured in amperes.

Symbol:

```text
A
```

In small electronics, current is often measured in milliamps.

Symbol:

```text
mA
```

Useful conversions:

```text
1 A = 1000 mA
1 mA = 0.001 A
10 mA = 0.010 A
20 mA = 0.020 A
```

For the Week 01 LED circuit, a common target current is around:

```text
10 mA = 0.010 A
```

This is enough to make many LEDs visible while staying conservative and safer for beginner work.

---

## 4. The Core Idea: Current Requires a Complete Path

Current does not flow just because one wire is connected.

Current needs a complete loop.

For the Week 01 LED circuit, a simplified path is:

```text
Arduino output pin → resistor → LED anode → LED cathode → GND → Arduino internal return path
```

If any part of that path is broken, current will not flow correctly.

A beginner may think:

> “The LED is connected to the Arduino pin, so it should turn on.”

An intern asks:

> “Is there a complete current path from the output pin, through the resistor and LED, back to GND?”

That question is much stronger.

---

## 5. Historical and Engineering Context

Current became a central concept as scientists and engineers learned to distinguish between electrical potential and actual charge movement.

Early electrical discoveries often involved static electricity: sparks, shocks, and charges that did not necessarily produce continuous flow. Batteries and circuits allowed more controlled current to flow through conductors and components.

In modern engineering, current is everywhere:

- LED current.
- Motor current.
- Battery discharge current.
- Sensor supply current.
- Microcontroller pin current.
- Charging current.
- Fault current.
- Short-circuit current.

A professional engineer pays attention to current because current is often what causes heat, component stress, and failure.

A useful saying:

> Voltage gets attention. Current often causes the damage.

That is not a perfect law, but it is a helpful warning.

---

## 6. Professional Context

Current is one of the most important design constraints in electrical and embedded systems.

| Professional Area | Current Concern |
|---|---|
| Embedded systems | GPIO pin current limits, sensor current draw |
| Robotics | Motor stall current, servo current, battery current |
| Power electronics | Converter current, switching current, thermal stress |
| Consumer devices | Battery life, charging current, USB current limits |
| Industrial controls | Relay coil current, PLC output current |
| Automotive | Fuse ratings, harness current, actuator current |
| PCB design | Trace width, current capacity, heat |
| Safety systems | Fault current, overload protection, fusing |

In Week 01, current appears in a small LED circuit.

But the habit is the same as in larger systems:

```text
Know how much current is expected.
Know what limits the current.
Know what could happen if current is too high.
```

---

## 7. Vocabulary

| Term | Meaning |
|---|---|
| Current | Flow of electric charge through a circuit path. |
| Ampere | Unit of current, symbol `A`. |
| Milliamp | One-thousandth of an ampere, symbol `mA`. |
| Conventional current | Engineering convention that current flows from positive to negative. |
| Electron flow | Physical electron movement, generally from negative to positive in conductors. |
| Load | Component or device that uses electrical energy. |
| Series path | One current path through components connected end-to-end. |
| Short circuit | Very low-resistance path that can allow excessive current. |
| Open circuit | Broken path where current cannot flow. |
| Current limiting | Controlling current to protect components. |
| Pin current limit | Maximum current a microcontroller pin can safely source or sink. |
| Source current | Current supplied by a pin or power source. |
| Sink current | Current absorbed into a pin or ground path. |

---

## 8. Conventional Current vs Electron Flow

This can confuse beginners.

In engineering diagrams, current is usually shown as flowing from positive to negative. This is called conventional current.

In many metal conductors, electrons physically move from negative toward positive.

Both descriptions can be used, but in beginner circuit analysis and most engineering documentation, use conventional current.

For Week 01, describe the LED current path as:

```text
Arduino pin HIGH → resistor → LED → GND
```

This follows conventional current.

Do not let the electron-flow detail distract you in Week 01. The practical goal is to understand the path, direction, and limits.

---

## 9. Current Is Not Voltage

Voltage and current are related, but they are not the same.

| Concept | Meaning | Unit | Week 01 Example |
|---|---|---|---|
| Voltage | Electrical potential difference | Volts | Pin 8 HIGH ≈ 5V relative to GND |
| Current | Flow of charge | Amps | LED current ≈ 9mA |
| Resistance | Opposition to current flow | Ohms | LED resistor = 330Ω |

A circuit can have voltage with little or no current if the path is incomplete.

Example:

- Pin 8 may measure 5V relative to GND.
- LED may still be off.
- Why?
  - LED could be reversed.
  - Ground may be missing.
  - Resistor may not be in series.
  - Breadboard row may be wrong.
  - Circuit path may be open.

This is a key lesson:

> Voltage is a condition. Current requires a path.

---

## 10. Current and the LED

An LED needs current to emit light.

However, an LED is not a normal light bulb. It is a diode. Once forward-biased, it can allow current to increase quickly if not controlled.

That is why the LED needs a current-limiting resistor.

Without a resistor, the LED may draw too much current.

Possible results:

- LED burns out.
- LED becomes permanently dim.
- Arduino output pin is damaged.
- USB supply protection may activate.
- Circuit behaves unpredictably.

A resistor is not optional decoration. It is protection.

---

## 11. Current-Limiting Resistor

The current-limiting resistor controls how much current flows through the LED path.

For a simple LED circuit:

```text
Arduino pin → resistor → LED → GND
```

The same current flows through the resistor and LED because they are in series.

The resistor uses the remaining voltage after the LED forward voltage drop.

Example:

```text
Arduino output voltage ≈ 5V
Red LED forward voltage ≈ 2V
Voltage across resistor ≈ 3V
Resistor = 330Ω
```

Use Ohm’s Law:

```text
I = V / R
I = 3V / 330Ω
I ≈ 0.0091A
I ≈ 9.1mA
```

That is a reasonable current for a beginner LED lab.

---

## 12. Why Each LED Needs Its Own Resistor

In Week 01, the intern must use one resistor per LED.

Do not share one resistor between two independently controlled LEDs.

Why?

Each LED path needs its own current limiting.

If two LEDs share one resistor, current may not divide evenly. Differences in LED color, forward voltage, and wiring can cause one LED to receive more current than the other.

For independent Arduino pins, each LED should have its own series resistor:

```text
Pin 8 → resistor → LED 1 → GND
Pin 9 → resistor → LED 2 → GND
```

This makes each current path controlled and easier to analyze.

---

## 13. Current Direction in the Week 01 Circuit

When the Arduino pin is HIGH, the pin is at a higher voltage than GND.

Conventional current path:

```text
Pin 8 HIGH → resistor → LED anode → LED cathode → GND
```

If the LED is reversed, current is blocked or greatly reduced, so the LED does not light.

That is why LED polarity matters.

The current must pass through the LED in the correct direction.

---

## 14. Open Circuit vs Short Circuit

These two ideas are essential.

### Open circuit

An open circuit is a broken path.

Current cannot complete the loop.

Example:

```text
A jumper wire is missing from LED cathode to GND.
```

Result:

```text
Little or no current flows.
LED stays off.
```

### Short circuit

A short circuit is a very low-resistance path that allows excessive current.

Example:

```text
Arduino 5V is connected directly to GND.
```

Result:

```text
Very high current may flow.
Power source may shut down.
Board or cable may be damaged.
```

In Week 01, the intern must avoid shorting 5V or output pins directly to GND.

---

## 15. Current and Heat

Current creates heating when it flows through resistance.

The relationship appears in power formulas:

```text
P = I² × R
```

This means if current doubles, heating effect can increase significantly.

In the Week 01 LED circuit, current is small, so heat is usually not obvious.

But the principle is important.

In motors, power supplies, PCB traces, and industrial systems, current-related heating can be a major design constraint.

A professional engineer thinks:

> “How much current flows here, and can this component safely handle it?”

---

## 16. Should the Intern Measure Current Directly?

In Week 01, the intern should usually **estimate current indirectly** using voltage and resistance.

Why?

Direct current measurement requires placing the meter in series with the circuit. If done incorrectly, it can short the circuit or damage the meter.

For beginners, a safer method is:

1. Measure voltage across the resistor.
2. Use Ohm’s Law:

```text
I = Vresistor / R
```

Example:

```text
Measured resistor voltage = 2.95V
Resistor value = 330Ω

I = 2.95V / 330Ω
I = 0.00894A
I ≈ 8.94mA
```

This gives a safe estimate of LED current.

Important:

> Do not move the multimeter lead to a current port or measure current directly unless specifically instructed and supervised.

---

## 17. Unit Conversion: Amps and Milliamps

Ohm’s Law uses amps, not milliamps.

Common conversions:

| Milliamps | Amps |
|---:|---:|
| 1mA | 0.001A |
| 5mA | 0.005A |
| 10mA | 0.010A |
| 15mA | 0.015A |
| 20mA | 0.020A |
| 100mA | 0.100A |
| 500mA | 0.500A |
| 1000mA | 1.000A |

### Common mistake

Wrong:

```text
10mA = 10A
```

Correct:

```text
10mA = 0.010A
```

That decimal point matters.

Using 10 instead of 0.010 in calculations can produce dangerous resistor choices.

---

## 18. Guided Example 1 — Convert Current Units

Convert 10mA to amps.

Step-by-step:

```text
1A = 1000mA
10mA = 10 / 1000 A
10mA = 0.010A
```

Convert 0.015A to milliamps:

```text
0.015A × 1000 = 15mA
```

Intern explanation:

> “I converted milliamps to amps because Ohm’s Law calculations use amperes.”

---

## 19. Guided Example 2 — Estimate LED Current

Given:

```text
Arduino output voltage = 5V
Red LED forward voltage = 2V
Resistor = 330Ω
```

Voltage across resistor:

```text
Vresistor = 5V - 2V
Vresistor = 3V
```

Current:

```text
I = V / R
I = 3V / 330Ω
I = 0.00909A
I ≈ 9.1mA
```

This is a reasonable LED current.

---

## 20. Guided Example 3 — Compare 220Ω and 330Ω

Assume:

```text
Supply voltage = 5V
LED forward voltage = 2V
Voltage across resistor = 3V
```

### With 220Ω

```text
I = 3V / 220Ω
I = 0.0136A
I ≈ 13.6mA
```

### With 330Ω

```text
I = 3V / 330Ω
I = 0.0091A
I ≈ 9.1mA
```

### Interpretation

The 220Ω resistor allows more current, so the LED may be brighter.

The 330Ω resistor allows less current, so it is more conservative.

For Week 01, 330Ω is usually a good safe choice.

---

## 21. Guided Example 4 — Estimate Current from Measurement

This is the most engineering-like method for Week 01.

Measured:

```text
Voltage across resistor = 2.92V
Resistor = 330Ω
```

Calculate:

```text
I = V / R
I = 2.92V / 330Ω
I = 0.00885A
I ≈ 8.85mA
```

Intern explanation:

> “I estimated LED current by measuring the voltage across the resistor and dividing by the resistor value.”

This is stronger than guessing.

---

## 22. Current Evidence Table Template

Create or update:

```text
test_logs/measurement_table.md
```

Add current-related rows:

```markdown
# Current Estimation Table
```
| Measurement ID | Item | Resistor Value | Measured Resistor Voltage | Calculated Current | Notes |
|---|---|---:|---:|---:|---|
| CE-01 | LED 1 current estimate | 330Ω | | | Calculated using I = V/R |
| CE-02 | LED 2 current estimate | 330Ω | | | Calculated using I = V/R |


Do not invent values. Use actual measurements from the Week 01 circuit.

---

## 23. Reading Current Like an Engineer

Current is not always directly visible.

The LED brightness gives a clue, but brightness is not a measurement.

A stronger intern asks:

1. What current did I expect?
2. What resistor did I use?
3. What voltage did I measure across the resistor?
4. What current does Ohm’s Law estimate?
5. Is that current reasonable?
6. Does the LED behavior match the estimate?
7. Is the microcontroller pin likely protected?

### Example

Expected:

```text
About 9mA through LED 1
```

Measured resistor voltage:

```text
2.95V
```

Calculation:

```text
I = 2.95V / 330Ω
I ≈ 8.94mA
```

Interpretation:

> “The calculated current is close to the expected 9mA, so the resistor appears to be limiting LED current properly.”

---

## 24. Common Mistakes

| Mistake | Why It Is a Problem | Correction |
|---|---|---|
| Thinking voltage and current are the same | Leads to wrong diagnosis | Voltage is difference; current is flow |
| Forgetting current needs a complete path | Circuit may not work | Trace the loop from source to return |
| Omitting the resistor | Excessive current may damage LED or pin | Use one series resistor per LED |
| Sharing one resistor between independent LEDs | Current may not divide predictably | Use one resistor per LED |
| Using 10 instead of 0.010 for 10mA | Calculation becomes wrong | Convert mA to A correctly |
| Measuring current directly without knowing how | Meter or circuit may be damaged | Estimate current using resistor voltage |
| Assuming brightness equals safe current | Brightness is not measurement | Calculate or estimate current |
| Ignoring pin current limits | Microcontroller can be damaged | Keep LED current conservative |
| Thinking an open circuit has current | No complete loop means no current | Verify return path to GND |
| Creating a short circuit | Excess current can damage equipment | Avoid direct 5V-to-GND paths |

---

## 25. Consequences of Misunderstanding Current

If current is misunderstood, an intern may:

- Omit resistors.
- Burn out LEDs.
- Damage microcontroller output pins.
- Create short circuits.
- Misinterpret voltage readings.
- Build circuits that work briefly but fail later.
- Choose unsafe component values.
- Ignore heat in larger systems.
- Overload batteries, USB ports, or power supplies.
- Develop habits that become dangerous in higher-power projects.

Week 01 uses small parts, but the lesson is serious.

Current is often where damage begins.

---

## 26. Practice Ladder

The practice ladder checks whether the intern understands current deeply enough to use it safely.

### Level 1 — Easy: Define and Convert

Complete:

1. Define current in your own words.
2. Identify the unit and symbol.
3. Convert:

```text
5mA = ______ A
10mA = ______ A
20mA = ______ A
0.015A = ______ mA
0.100A = ______ mA
```

Expected output:

```text
Current is the flow of electric charge. It is measured in amperes. In small circuits, I often use milliamps.
```

Evidence:

```text
docs/concept_notes.md
```

---

### Level 2 — Intermediate: Explain Current Limiting

Complete:

1. Explain why an LED needs current.
2. Explain why an LED also needs current limiting.
3. Draw or describe the current path:

```text
Arduino pin → resistor → LED → GND
```

4. Explain why the resistor must be in series.

Expected output:

```text
The LED needs current to emit light, but too much current can damage it. The resistor limits current because it is placed in series with the LED, so the same current flows through both components.
```

Evidence:

```text
docs/concept_notes.md
diagrams/circuit_diagram.png
```

---

### Level 3 — Advanced: Calculate and Compare Current

Complete current calculations for a red LED.

Assume:

```text
Supply voltage = 5V
LED forward voltage = 2V
Voltage across resistor = 3V
```

Calculate approximate current for:

| Resistor | Current Calculation | Approximate Current |
|---:|---|---:|
| 220Ω | `3V / 220Ω` | |
| 330Ω | `3V / 330Ω` | |
| 1000Ω | `3V / 1000Ω` | |

Explain:

1. Which resistor allows the most current?
2. Which resistor allows the least current?
3. Which LED would likely be brightest?
4. Which value is more conservative for Week 01?
5. Which resistor would you choose and why?

Evidence:

```text
docs/current_calculation_notes.md
```

---

### Level 4 — Expert: Estimate Current from Measurement and Diagnose

Complete:

1. Measure voltage across LED 1 resistor while LED 1 is ON.
2. Record resistor value.
3. Calculate current using:

```text
I = Vresistor / R
```

4. Decide whether the current is reasonable.
5. If the LED is too bright, too dim, or off, explain what current-related issue may exist.
6. Document your diagnostic logic.

Required output:

```text
Measured resistor voltage = ______ V
Resistor value = ______ Ω
Calculated current = ______ A = ______ mA
Interpretation = ______
```

Evidence:

```text
test_logs/measurement_table.md
docs/current_diagnostic_notes.md
```

Expected result:

```text
The intern can use voltage and resistance to estimate current safely and explain whether the LED circuit is operating within a reasonable range.
```

---

## 27. Apply This Session to the Main Lab

During the LED Status Controller lab, current appears in these decisions:

- Selecting resistor values.
- Using one resistor per LED.
- Avoiding direct LED-to-pin connections without resistance.
- Keeping current conservative.
- Estimating LED current from resistor voltage.
- Explaining why the microcontroller pin should not be overloaded.
- Troubleshooting LEDs that are too bright, dim, or off.

Do not treat current as an isolated concept.

Current is part of the design logic that makes the circuit safe.

---

## 28. Required Evidence for This Session

Save:

```text
docs/concept_notes.md
docs/current_calculation_notes.md
test_logs/measurement_table.md
```

Recommended additional evidence:

```text
docs/current_diagnostic_notes.md
evidence/resistor_voltage_measurement_led1.jpg
evidence/resistor_voltage_measurement_led2.jpg
```

Your evidence must show:

```text
[ ] You converted mA to A correctly.
[ ] You explained why LEDs need current limiting.
[ ] You calculated expected current for at least one resistor.
[ ] You used one resistor per LED.
[ ] You estimated current from measured resistor voltage if measurement is available.
```

---

## 29. Validation Checklist

Before completing Session 06, verify:

```text
[ ] I can define current in my own words.
[ ] I can explain the difference between voltage and current.
[ ] I can convert mA to A and A to mA.
[ ] I can explain why current needs a complete path.
[ ] I can trace the LED current path.
[ ] I can explain why the LED needs a resistor.
[ ] I can explain why each LED needs its own resistor.
[ ] I can estimate current using I = V/R.
[ ] I can explain why direct current measurement is not required in Week 01.
[ ] I can identify current-related risks.
[ ] I can document current calculations professionally.
```

---

## 30. Mentor Review Questions

A mentor or self-review should ask:

1. What is current?
2. What unit is current measured in?
3. What is the difference between amps and milliamps?
4. Convert 10mA to amps.
5. Why does current require a complete path?
6. What is the current path through LED 1?
7. Why does the LED need current?
8. Why can too much current damage an LED?
9. Why does each LED need its own resistor?
10. What happens if the LED is connected without a resistor?
11. How can you estimate LED current without directly measuring current?
12. What voltage do you need to measure to estimate LED current?
13. What is the approximate current through a 330Ω resistor with 3V across it?
14. What current-related evidence did you document?
15. How would you explain current in an internship interview?

If the intern cannot answer these questions, Session 06 is not complete.

---

## 31. Reflection Prompt

Write 150–250 words:

> Before this session, I thought current meant...
>
> Now I understand that current is...
>
> The reason current limiting matters is...
>
> One current-related mistake I must avoid is...
>
> I estimated or calculated current by...

Requirements:

- Mention at least one unit conversion.
- Mention why current needs a complete path.
- Mention why the LED needs a resistor.
- Mention one current-related risk.
- Avoid saying only “current is electricity.”

---

## 32. Interview Explanation

Use this model, but personalize it with your actual values:

> “In Week 01, I learned that current is the flow of electric charge through a complete circuit path. I used a resistor in series with each LED to limit current and protect the LED and Arduino pin. I converted milliamps to amps for calculations and used Ohm’s Law to estimate LED current from the voltage across the resistor.”

A stronger version includes real numbers:

> “For example, with approximately 3V across a 330 ohm resistor, the estimated LED current was about 9mA. That helped confirm the LED circuit was operating in a reasonable range.”

---

## 33. Completion Criteria

Session 06 is complete only when:

```text
[ ] The intern explains current as flow of charge.
[ ] The intern understands current requires a complete circuit path.
[ ] The intern converts between mA and A correctly.
[ ] The intern explains why LEDs need current limiting.
[ ] The intern explains why one resistor per LED is required.
[ ] The intern calculates current for at least one resistor value.
[ ] The intern documents current calculations.
[ ] The intern connects current to safe circuit design.
[ ] The intern can explain a current-related failure scenario.
[ ] The intern can explain current professionally in an interview-style answer.
```

---

## 34. Closing Mentor Note

Current is easy to underestimate because you cannot see it directly.

You see its effects:

- An LED turns on.
- A resistor warms up.
- A motor spins.
- A fuse blows.
- A component fails.

An intern must learn to think beyond the visible effect.

Do not only ask:

> “Did the LED turn on?”

Ask:

> “How much current is flowing, what limits it, and is that safe?”

That is the engineering question.

A simple LED circuit teaches a professional habit:

```text
Control the current.
Protect the components.
Document the reasoning.
Explain the decision.
```

That is the ORION standard.
