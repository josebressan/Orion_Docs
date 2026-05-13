# Session 05 — Voltage

> ORION rule: do not treat this as a definition-only topic. Learn it, practice it, apply it, validate it, document it, and explain it like an intern.

---

## 1. Session Mission

In this session, you will learn voltage as an engineering concept, not as a vocabulary word.

Many beginners memorize:

> “Voltage is electrical potential difference.”

That sentence is correct, but by itself it is not enough.

An ORION intern must understand voltage well enough to:

- Explain what voltage means.
- Understand why voltage is always measured between two points.
- Use voltage to reason about circuit behavior.
- Measure voltage safely with a multimeter.
- Interpret HIGH and LOW output states on an Arduino.
- Recognize when a voltage reading is expected, suspicious, or wrong.
- Use voltage measurements to troubleshoot a circuit.
- Document voltage evidence in a professional engineering record.

By the end of this session, you should not only say:

> “Voltage is measured in volts.”

You should be able to say:

> “I measured voltage between Arduino 5V and GND, between a digital output pin and GND, and across components in my LED circuit. I used those measurements to verify power, pin behavior, voltage drops, and circuit reference points.”

That is the level of understanding expected from an intern.

---

## 2. Why This Session Matters

Voltage is one of the first concepts in electrical engineering, but it is also one of the easiest to misunderstand.

A beginner may think voltage is “inside a wire” or “at a point.” A stronger intern understands that voltage is a comparison between two points.

This matters because almost every electrical decision depends on voltage:

- Can this component be powered safely?
- Is this pin HIGH or LOW?
- Is the sensor receiving the correct supply voltage?
- Is the ground reference connected?
- Is the LED getting enough voltage to turn on?
- Is a battery too low?
- Is a power rail shorted or disconnected?
- Is the microcontroller output behaving as expected?

Voltage is often the first measurement an engineer takes when a circuit does not work.

When hardware fails, one of the first questions is usually:

> “Do we have the correct voltage where we expect it?”

If the answer is no, the system may never work, no matter how good the code is.

---

## 3. What This Concept Means

Voltage is electrical potential difference between two points.

It is measured in volts, symbol `V`.

A more practical beginner-friendly definition is:

> Voltage is the electrical difference between two points that can push electric charge through a complete circuit.

The important phrase is:

> between two points

Voltage is not measured “at one point” by itself. Voltage always needs a reference.

When you say:

> “The Arduino pin is 5V.”

A more precise statement is:

> “The Arduino pin is approximately 5V relative to GND.”

That phrase “relative to GND” matters.

---

## 4. The Core Idea: Voltage Is a Difference

Think about height.

If one shelf is 5 feet above the floor, that height only makes sense because the floor is the reference point.

If someone asks:

> “How high is the shelf?”

You silently assume:

> “Compared to the floor.”

Voltage works similarly.

When you measure voltage, you are asking:

> “How different is the electrical potential at this point compared to that point?”

In most beginner circuits, the comparison point is GND.

So when you measure Arduino 5V to GND, you are measuring the electrical potential difference between:

- the 5V pin,
- and the GND pin.

If the meter reads approximately 5V, it means the 5V point is about 5 volts higher in electrical potential than GND.

---

## 5. Historical Context

Voltage is named after Alessandro Volta, an Italian scientist known for early work in electricity and for inventing the voltaic pile, one of the first electrical batteries.

The battery was revolutionary because it provided a more continuous source of electrical potential difference than earlier static electricity experiments.

Before practical batteries, electricity was often observed as sudden sparks or static effects. Batteries helped engineers and scientists create controlled circuits, study current, and eventually build the electrical world we live in today.

This history matters because voltage is not just a classroom word. It became part of the foundation that made electrical systems controllable.

A simple Arduino 5V pin is part of that long engineering story: a controlled electrical potential used to power and signal a circuit.

Small lab, big lineage.

---

## 6. Professional Context

Engineers work with voltage constantly.

Examples:

| Field | Voltage Example |
|---|---|
| Embedded systems | 5V, 3.3V, GPIO HIGH/LOW levels |
| Robotics | Battery voltage, motor supply voltage, sensor voltage |
| Power systems | Distribution voltage, transformers, protection systems |
| Consumer electronics | USB 5V, lithium battery cells, charging circuits |
| Industrial controls | 24V control systems, PLC input/output signals |
| Automotive | 12V battery systems, 5V sensors, high-voltage EV systems |
| Data centers | Power supplies, voltage regulation, grounding |

In Week 01, you are using a small 5V Arduino circuit. But the habit you are learning scales.

Today you measure 5V.

Later you may measure:

- 3.3V logic rails,
- 12V motor supplies,
- 24V control signals,
- battery pack voltage,
- sensor output voltage,
- voltage drops across connectors,
- voltage sag under load.

The principle remains:

> Measure between two points. Compare expected to actual. Decide what the result means.

---

## 7. Vocabulary

| Term | Meaning |
|---|---|
| Voltage | Electrical potential difference between two points. |
| Volt | Unit of voltage. |
| Potential difference | Another term for voltage; the difference in electrical potential. |
| Reference point | The point used for comparison when measuring voltage. |
| GND | Common reference point in many circuits. |
| Voltage drop | Voltage measured across a component. |
| Supply voltage | Voltage provided to power a circuit or component. |
| Logic voltage | Voltage level used by a digital system to represent HIGH and LOW. |
| HIGH | Digital output state near the board’s logic voltage. |
| LOW | Digital output state near GND. |
| DC voltage | Voltage that does not alternate direction like AC. Arduino circuits usually use DC. |
| AC voltage | Alternating voltage, such as household mains electricity. Not used in this Week 01 lab. |
| Floating | A point that is not clearly connected to a defined voltage reference. |

---

## 8. The Unit: Volt

Voltage is measured in volts.

Symbol:

```text
V
```

Examples:

```text
5V
3.3V
1.8V
12V
24V
```

For Week 01:

| Item | Typical Voltage |
|---|---:|
| Arduino 5V pin to GND | About 5V |
| Arduino digital pin HIGH to GND | About 5V |
| Arduino digital pin LOW to GND | About 0V |
| Red LED voltage drop | About 1.8V–2.2V |
| Blue LED voltage drop | About 3.0V–3.3V |
| GND to GND | About 0V |

Important:

Values may not be exact. A reading of 4.92V may be reasonable for a 5V USB-powered board.

Engineering is not only about exact numbers. It is about expected ranges and interpretation.

---

## 9. Voltage Is Not Current

Beginners often mix up voltage and current.

They are related, but they are not the same.

| Concept | Simple Meaning | Unit |
|---|---|---|
| Voltage | Electrical difference or “push” | Volts |
| Current | Flow of electric charge | Amperes |
| Resistance | Opposition to current flow | Ohms |

A circuit can have voltage present but no meaningful current flowing if the path is incomplete.

Example:

If an Arduino pin is HIGH but the LED circuit is open, the pin may still measure near 5V relative to GND, but the LED will not light because current cannot complete the path.

This is why voltage measurement is powerful but must be interpreted with circuit context.

---

## 10. Voltage Requires a Reference

A multimeter has two probes for voltage measurement:

- Black probe.
- Red probe.

The meter displays the difference between the red probe and the black probe.

If the black probe is on GND and the red probe is on 5V, the meter may show:

```text
+5.00V
```

If you reverse the probes, the meter may show:

```text
-5.00V
```

The magnitude is the same, but the sign changed because the reference changed.

This is an important lesson:

> Voltage polarity depends on which point you call the reference.

For Week 01, place the black probe on GND for most measurements. This keeps readings easier to interpret.

---

## 11. GND Is Not Magic

GND is a reference point in the circuit.

In a small Arduino circuit, GND is usually treated as 0V.

But GND is not magic. It is not a trash can for electricity. It is not “where electricity disappears.”

GND provides the return reference and completes the circuit path.

For an LED connected to an Arduino pin, current needs a path like:

```text
Arduino output pin → resistor → LED → GND → Arduino board circuitry
```

If GND is missing, the circuit path may be incomplete.

A beginner may look at a circuit and say:

> “The LED is connected to the pin, so it should work.”

An intern asks:

> “Is there a complete path back to GND?”

That is a better engineering question.

---

## 12. Voltage in the Week 01 LED Circuit

The Week 01 circuit uses voltage in several places.

### Arduino 5V rail

The Arduino provides a 5V supply pin. This is used as a reference for what the board can provide.

### Digital output HIGH

When a digital output pin is set HIGH, it outputs voltage near the board’s logic voltage.

For an Arduino Uno-style board, this is typically near 5V.

### Digital output LOW

When a digital output pin is set LOW, it is near GND, approximately 0V.

### LED voltage drop

When an LED is forward-biased and conducting, it has a voltage drop across it.

This depends on LED color and type.

### Resistor voltage drop

The resistor gets the remaining voltage after the LED drop.

If the supply is 5V and the LED drop is about 2V, the resistor drop may be about 3V.

This matters because the resistor voltage drop is what determines current through Ohm’s Law:

```text
I = V / R
```

Where `V` is the voltage across the resistor.

---

## 13. Analogy: Water Pressure

A common analogy is water pressure.

| Electrical Concept | Water Analogy |
|---|---|
| Voltage | Pressure difference |
| Current | Flow of water |
| Resistance | Restriction in pipe |
| Battery or supply | Pump |
| Wire | Pipe |

This analogy helps, but do not take it too far.

Voltage is not literally water pressure. Electrons are not water. Circuits have details that the analogy cannot fully explain.

Use the analogy as a doorway, not as the whole house.

A good intern can say:

> “The water analogy helps me imagine voltage as a difference that can cause flow, but in real circuits I still need measurements, diagrams, and formulas.”

---

## 14. Voltage Drop

A voltage drop is the voltage measured across a component.

Example:

```text
Red probe on one side of LED.
Black probe on the other side of LED.
Meter reads about 2V.
```

That means the LED has about a 2V voltage drop while it is conducting.

For the resistor:

```text
Red probe on one side of resistor.
Black probe on the other side of resistor.
Meter reads about 3V.
```

That means the resistor has about a 3V voltage drop.

In a simple series LED circuit, the LED voltage drop plus resistor voltage drop should be close to the supply voltage.

Example:

```text
LED drop ≈ 2V
Resistor drop ≈ 3V
Total ≈ 5V
```

This is not a random coincidence. It is part of how voltage distributes across components in a circuit path.

---

## 15. Expected Voltage Values in Week 01

Use this table as a sanity check.

| Measurement | Expected Approximate Value | Meaning |
|---|---:|---|
| Arduino 5V to GND | ~5V | Board power is available |
| Arduino GND to GND | ~0V | Same reference point |
| Pin 8 HIGH to GND | ~5V | Output is HIGH |
| Pin 8 LOW to GND | ~0V | Output is LOW |
| Pin 9 HIGH to GND | ~5V | Output is HIGH |
| Pin 9 LOW to GND | ~0V | Output is LOW |
| Red LED voltage drop | ~1.8V–2.2V | LED is conducting |
| Blue LED voltage drop | ~3.0V–3.3V | LED is conducting |
| Resistor voltage drop | Remaining voltage | Resistor is limiting current |

Do not panic if a reading is slightly different.

Do investigate if the reading is very different.

Example:

- Expected 5V, measured 4.95V: likely okay.
- Expected 5V, measured 0V: something may be disconnected, off, or configured incorrectly.
- Expected 0V, measured 5V: pin may not be LOW, code may not match, or measurement point may be wrong.
- Expected LED drop, measured 0V: LED may not be conducting or probes may be on the same node.
- Expected resistor drop, measured 0V: no current may be flowing or the resistor may be bypassed.

---

## 16. Measurement Safety

Week 01 uses low voltage, but measurement discipline still matters.

### Safety rules

```text
[ ] Use DC voltage mode for Arduino voltage measurements.
[ ] Place the black probe on GND for reference measurements.
[ ] Avoid touching probe tips together across 5V and GND.
[ ] Do not measure current unless instructed; current measurement requires a different setup.
[ ] Disconnect power before moving wires.
[ ] If the circuit gets hot or smells unusual, disconnect immediately.
```

### Important warning

Voltage measurement is usually made in parallel with a component or between a point and reference.

Current measurement is different and can damage the meter or circuit if done incorrectly.

In this session, focus on voltage only.

---

## 17. Multimeter Setup for DC Voltage

Most multimeters have a setting for DC voltage.

Common symbols:

```text
V⎓
VDC
DCV
```

The exact symbol depends on the meter.

### Step-by-step setup

1. Insert the black probe into the COM port.
2. Insert the red probe into the voltage port, often labeled `VΩmA` or similar.
3. Set the dial to DC voltage.
4. Choose a range above 5V if the meter is manual range.
5. Place black probe on GND.
6. Place red probe on the point being measured.
7. Read the value.
8. Record the value and context.

### If using an auto-ranging meter

The meter chooses the range automatically.

### If using a manual-ranging meter

Select a range that can measure 5V, such as 20V DC.

Do not select resistance mode while the circuit is powered.

---

## 18. Guided Measurement 1 — Arduino 5V to GND

### Goal

Verify that the Arduino board has a 5V supply available.

### Setup

- Board powered by USB.
- Multimeter set to DC voltage.
- Black probe on Arduino GND.
- Red probe on Arduino 5V pin.

### Expected result

```text
Approximately 5V
```

Example acceptable readings:

```text
4.85V
4.96V
5.02V
```

### What this proves

This proves that the board has a 5V supply reference available.

### What this does not prove

It does not prove that your LED circuit is wired correctly.

It does not prove that your code is working.

It only proves the board’s 5V rail is present.

### Evidence to record

```text
Measurement: Arduino 5V to GND
Expected: ~5V
Actual: _______
Black probe: Arduino GND
Red probe: Arduino 5V
Evidence photo: optional
Notes: _______
```

---

## 19. Guided Measurement 2 — Output Pin HIGH to GND

### Goal

Verify that a digital output pin produces voltage when set HIGH.

### Setup

- Upload code that sets pin 8 HIGH long enough to measure.
- Black probe on Arduino GND.
- Red probe on pin 8.

### Expected result

```text
Approximately 5V
```

### What this proves

This supports the claim that the pin is outputting a HIGH signal.

### What this does not prove

It does not prove the LED is wired correctly.

If the pin is HIGH but the LED is off, the problem may be:

- Reversed LED.
- Missing resistor path.
- Missing GND.
- Wrong breadboard row.
- Broken jumper wire.
- Wrong physical connection.

### Intern-level explanation

> “I measured pin 8 relative to GND while the code set the pin HIGH. The reading was approximately 5V, which supports that the pin output was behaving as expected.”

---

## 20. Guided Measurement 3 — Output Pin LOW to GND

### Goal

Verify that a digital output pin goes near 0V when set LOW.

### Setup

- Upload code that sets pin 8 LOW long enough to measure.
- Black probe on Arduino GND.
- Red probe on pin 8.

### Expected result

```text
Approximately 0V
```

### What this proves

This supports the claim that the pin can switch to LOW.

### If the reading is not near 0V

Possible causes:

- Code is not currently setting the pin LOW.
- Wrong pin is being measured.
- Pin number in code does not match wiring.
- Meter probe is on the wrong location.
- The circuit is wired in a way that affects the reading.

### Evidence to record

Record the reading in:

```text
test_logs/measurement_table.md
```

---

## 21. Guided Measurement 4 — Voltage Across the LED

### Goal

Measure the LED voltage drop while it is ON.

### Setup

- LED must be ON.
- Place one probe on the LED anode side.
- Place the other probe on the LED cathode side.

### Expected result

Depends on LED color.

Approximate examples:

| LED Color | Expected Forward Voltage |
|---|---:|
| Red | ~1.8V–2.2V |
| Green | ~2.0V–3.2V |
| Blue | ~3.0V–3.3V |
| White | ~3.0V–3.3V |

### Important note

If the reading is negative, your probes are reversed. That is not automatically bad. It means the polarity of the measurement is reversed.

### What this proves

This supports that the LED is conducting and has a forward voltage drop.

---

## 22. Guided Measurement 5 — Voltage Across the Resistor

### Goal

Measure voltage across the resistor while the LED is ON.

### Setup

- LED must be ON.
- Place probes on each side of the resistor.

### Expected result

The resistor voltage drop should be roughly:

```text
Supply voltage - LED voltage drop
```

Example:

```text
Supply voltage = 5V
LED drop = 2V
Resistor drop ≈ 3V
```

### Why this matters

This voltage is used to estimate current:

```text
I = Vresistor / R
```

Example:

```text
I = 3V / 330Ω
I ≈ 0.009A
I ≈ 9mA
```

That current is reasonable for a basic LED lab.

### What this proves

This supports that the resistor is in the current path and limiting current.

---

## 23. Voltage Evidence Table Template

Create:

```text
test_logs/measurement_table.md
```

Use this structure:

```markdown
# Week 01 Voltage Measurement Table
```
| Measurement ID | Measurement | Expected Value | Actual Value | Black Probe Location | Red Probe Location | What This Proves | Evidence File | Notes |
|---|---|---:|---:|---|---|---|---|---|
| VM-01 | Arduino 5V to GND | ~5.0V | | Arduino GND | Arduino 5V | Board 5V rail is available | | |
| VM-02 | Pin 8 HIGH to GND | ~5.0V | | Arduino GND | Pin 8 | Pin 8 outputs HIGH | | |
| VM-03 | Pin 8 LOW to GND | ~0.0V | | Arduino GND | Pin 8 | Pin 8 outputs LOW | | |
| VM-04 | Pin 9 HIGH to GND | ~5.0V | | Arduino GND | Pin 9 | Pin 9 outputs HIGH | | |
| VM-05 | Pin 9 LOW to GND | ~0.0V | | Arduino GND | Pin 9 | Pin 9 outputs LOW | | |
| VM-06 | LED 1 voltage drop | Depends on color | | LED cathode side | LED anode side | LED 1 is conducting | | |
| VM-07 | Resistor 1 voltage drop | Remaining voltage | | Lower potential side | Higher potential side | Resistor 1 is limiting current | | |


The actual values must come from the intern’s real circuit.

Do not invent measurements.

If you cannot complete a measurement, write why.

---

## 24. Reading Voltage Like an Engineer

A voltage reading is not just a number. It is a clue.

Ask:

1. What did I expect?
2. What did I measure?
3. Are those values close?
4. If not, what could explain the difference?
5. Does the measurement prove my claim?
6. What else do I need to measure?

### Example

Expected:

```text
Pin 8 HIGH ≈ 5V
```

Actual:

```text
Pin 8 HIGH = 0.01V
```

Possible explanations:

- Code did not upload.
- Pin 8 is not set HIGH.
- Wrong pin was measured.
- Board is not powered.
- Meter probe is not touching the pin.
- The code switches too fast to capture with the meter.

Engineering interpretation:

> “The measured voltage does not match the expected HIGH state. I need to verify the code, pin number, board power, and measurement point.”

---

## 25. Common Mistakes

| Mistake | Why It Is a Problem | Correction |
|---|---|---|
| Saying voltage is “at a point” | Voltage requires two points | Say “pin 8 relative to GND” |
| Using AC mode on a DC circuit | Reading may be wrong | Use DC voltage mode |
| Measuring the wrong pin | Evidence becomes invalid | Match code pin to physical pin |
| Forgetting GND reference | Reading may be meaningless | Put black probe on GND |
| Measuring while code changes too fast | Meter reading may jump | Use longer delay for measurement |
| Confusing voltage and current | Leads to wrong diagnosis | Remember voltage is difference; current is flow |
| Thinking 0V means “nothing exists” | 0V means no potential difference relative to reference | Interpret in context |
| Assuming pin HIGH means LED must turn on | Circuit path may still be wrong | Check LED, resistor, and GND path |
| Not recording expected values | Cannot judge actual readings | Write expected before measuring |
| Inventing values | Breaks engineering honesty | Record real values only |

---

## 26. Consequences of Misunderstanding Voltage

If voltage is misunderstood, an intern may:

- Connect components to the wrong voltage.
- Damage LEDs or sensors.
- Misread a multimeter.
- Assume a pin is working without measuring it.
- Forget that voltage is measured between two points.
- Confuse a wiring problem with a code problem.
- Fail to identify a missing ground.
- Use a component outside its safe voltage range.
- Document weak or misleading evidence.

In small circuits, misunderstanding voltage may burn out an LED.

In larger systems, voltage mistakes can damage equipment, create safety hazards, or injure people.

Week 01 is where safe habits begin.

---

## 27. Practice Ladder

The practice ladder checks depth of learning.

### Level 1 — Easy: Define and Identify

Complete:

1. Define voltage in your own words.
2. Identify the unit and symbol.
3. Explain why voltage must be measured between two points.
4. Identify the reference point used in the Week 01 circuit.

Expected output:

```text
Voltage is electrical potential difference between two points. It is measured in volts, symbol V. In my Arduino circuit, I usually measure voltage relative to GND.
```

Evidence:

```text
docs/concept_notes.md
```

---

### Level 2 — Intermediate: Measure a Known Voltage

Complete:

1. Set the multimeter to DC voltage.
2. Place black probe on Arduino GND.
3. Place red probe on Arduino 5V.
4. Record expected value.
5. Record actual value.
6. Explain whether the value is reasonable.

Expected output:

```text
Arduino 5V to GND measured ______V. This is reasonable / not reasonable because ______.
```

Evidence:

```text
test_logs/measurement_table.md
evidence/multimeter_arduino_5v_to_gnd.jpg
```

---

### Level 3 — Advanced: Compare HIGH and LOW Output States

Complete:

1. Upload code that makes pin 8 HIGH and LOW.
2. Measure pin 8 HIGH to GND.
3. Measure pin 8 LOW to GND.
4. Repeat for pin 9 if LED 2 is used.
5. Explain the difference.

Expected output:

```text
Pin 8 HIGH measured ______V relative to GND.
Pin 8 LOW measured ______V relative to GND.
This shows that the digital output changes electrical state when controlled by software.
```

Evidence:

```text
test_logs/measurement_table.md
test_logs/test_log.md
```

---

### Level 4 — Expert: Use Voltage to Troubleshoot

Scenario:

The LED does not turn on.

Use voltage measurements to determine whether the problem is likely:

- No board power.
- Wrong output pin.
- Pin not going HIGH.
- Missing GND.
- Reversed LED.
- Resistor not in series.
- Breadboard row mistake.
- Code timing too fast to measure.

Required diagnostic path:

```text
1. Measure Arduino 5V to GND.
2. Measure output pin HIGH to GND.
3. Measure output pin LOW to GND.
4. Measure voltage across the LED when it should be ON.
5. Measure voltage across the resistor when it should be ON.
6. Compare each result to expected values.
7. State the most likely cause.
8. Document the fix.
```

Evidence:

```text
docs/troubleshooting_notes.md
test_logs/measurement_table.md
```

Expected result:

```text
The intern can use voltage as a diagnostic tool instead of guessing.
```

---

## 28. Apply This Session to the Main Lab

During the LED Status Controller lab, voltage is used to prove:

- The Arduino board is powered.
- The output pins switch between HIGH and LOW.
- The LEDs have voltage drops.
- The resistors have voltage drops.
- The circuit has a valid reference to GND.
- The measured values support the test results.

Do not treat voltage measurement as a separate checkbox.

Use voltage measurement as part of your engineering evidence.

---

## 29. Required Evidence for This Session

Save:

```text
test_logs/measurement_table.md
docs/concept_notes.md
evidence/multimeter_arduino_5v_to_gnd.jpg
```

Recommended additional evidence:

```text
evidence/multimeter_pin8_high_voltage.jpg
evidence/multimeter_pin8_low_voltage.jpg
evidence/multimeter_led1_voltage_drop.jpg
evidence/multimeter_resistor1_voltage_drop.jpg
docs/troubleshooting_voltage_diagnostic.md
```

---

## 30. Validation Checklist

Before completing Session 05, verify:

```text
[ ] I can define voltage in my own words.
[ ] I can explain why voltage is measured between two points.
[ ] I can explain what GND means as a reference point.
[ ] I can set a multimeter to DC voltage mode.
[ ] I measured Arduino 5V to GND.
[ ] I measured at least one output pin HIGH to GND.
[ ] I measured at least one output pin LOW to GND.
[ ] I recorded expected and actual values.
[ ] I wrote where the black probe and red probe were placed.
[ ] I connected voltage measurements to test evidence.
[ ] I can explain what a surprising voltage reading might mean.
```

---

## 31. Mentor Review Questions

A mentor or self-review should ask:

1. What is voltage?
2. Why is voltage measured between two points?
3. What reference point did you use in the Arduino circuit?
4. What does GND mean in this lab?
5. What voltage did you measure between Arduino 5V and GND?
6. What did pin 8 measure when HIGH?
7. What did pin 8 measure when LOW?
8. What does a voltage drop mean?
9. What voltage did you measure across the LED?
10. What voltage did you measure across the resistor?
11. If the pin is HIGH but the LED is off, what could be wrong?
12. How did voltage measurements help prove your circuit behavior?
13. What would be unsafe about connecting a component to the wrong voltage?
14. How would you explain voltage in an internship interview?

If the intern cannot answer these questions, the session is not complete.

---

## 32. Reflection Prompt

Write 150–250 words:

> Before this session, I thought voltage meant...
>
> Now I understand that voltage is...
>
> The most important measurement I took was...
>
> One mistake I could make when measuring voltage is...
>
> Voltage helps me troubleshoot because...

Requirements:

- Mention at least one actual measured value.
- Mention the two points used for that measurement.
- Explain why GND matters.
- Avoid saying only “voltage is electricity.”

---

## 33. Interview Explanation

Use this model, but personalize it with your actual values:

> “In Week 01, I learned that voltage is electrical potential difference between two points. I practiced measuring voltage relative to GND using a multimeter. I measured the Arduino 5V rail, digital output HIGH and LOW states, and voltage drops across components in the LED circuit. This helped me verify that the board was powered, the output pins were switching correctly, and the LED circuit had expected behavior.”

A stronger version includes real numbers:

> “For example, pin 8 measured 4.95V relative to GND when HIGH and 0.02V when LOW. That measurement helped prove that the software-controlled output pin was changing electrical state as expected.”

---

## 34. Completion Criteria

Session 05 is complete only when:

```text
[ ] The intern explains voltage as potential difference, not just “electricity.”
[ ] The intern understands voltage requires two measurement points.
[ ] The intern identifies GND as the common reference point.
[ ] The intern measures Arduino 5V to GND.
[ ] The intern measures output HIGH and LOW voltage.
[ ] The intern records voltage readings in the measurement table.
[ ] The intern documents expected vs actual values.
[ ] The intern uses voltage evidence to support at least one test case.
[ ] The intern can explain one voltage-related troubleshooting scenario.
[ ] The intern can explain voltage professionally in an interview-style answer.
```

---

## 35. Closing Mentor Note

Voltage is one of the first serious ideas in electrical engineering.

It can feel simple because the word appears everywhere: 5V, 12V, battery voltage, USB voltage, sensor voltage.

But the real understanding begins when you stop treating voltage as a label and start treating it as a relationship between two points.

That is the shift from beginner to intern.

A beginner asks:

> “Is there voltage?”

An intern asks:

> “Voltage between which two points, under what condition, and compared to what expected value?”

That question is powerful.

Carry it into every future circuit.

That is the ORION standard.
