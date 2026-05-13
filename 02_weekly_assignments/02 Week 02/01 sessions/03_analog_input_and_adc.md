# Session 03 — Analog Input and ADC

## 1. Session Mission

Learn how a changing voltage becomes a numeric reading that the program can process.

## 2. What This Concept Means

Analog input allows the board to read a changing voltage instead of only two states such as HIGH or LOW.

The ADC converts that voltage into a numeric value the program can use.

## 3. Why This Matters

Many real sensors do not behave like simple on or off switches.

They produce values that vary across a range, and the program must interpret those values correctly.

## 4. Historical or Origin Context

Engineering systems often began with analog signals long before digital control became common.

ADCs became essential because computers and microcontrollers need numeric digital values in order to process analog behavior.

## 5. Professional Context

Analog input matters because many engineering signals vary continuously and need interpretation instead of simple on or off logic.

| Field | Example of analog input use |
|---|---|
| Environmental sensing | Read changing light, temperature, or humidity signals from a sensor front end. |
| Battery and power monitoring | Estimate voltage level or monitor discharge trends. |
| Motor and motion systems | Read position or feedback signals from potentiometers and other analog sources. |
| Industrial measurement | Interpret signals from pressure or process sensors through an analog channel. |
| Lab instrumentation | Capture changing measurement values for plotting, logging, or threshold checking. |

## 6. Core Vocabulary

- `analog input` — A continuously variable signal read by the board.
- `ADC` — Analog-to-digital converter.
- `resolution` — The number of discrete values the ADC can represent.
- `reference voltage` — The voltage used to interpret the input range.
- `raw reading` — The direct numeric value from the ADC.

## 7. Beginner-Friendly Explanation

The board cannot directly understand voltage as a human does.

It turns the voltage into a number.

That number changes when the input voltage changes.

## 8. Engineering-Level Explanation

The ADC samples the input voltage relative to a reference and maps it into a discrete numeric range.

On many Arduino Uno-style boards, that range is 0 to 1023.

Other boards may use a different range, so the interpretation must be documented.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

Basic analog read syntax:

```cpp
int analogValue = analogRead(A0);
```

Basic rule:

```text
higher input voltage → higher ADC reading
lower input voltage → lower ADC reading
```

## 10. Line-by-Line or Part-by-Part Explanation

`analogRead(A0)`  
Reads the voltage at analog pin `A0` and returns a numeric value.

`int analogValue`  
Stores that numeric value for later use.

## 11. Guided Examples

### Example 1 — Interpreting the ADC Range on an Arduino Uno-Style Board

Example interpretation on an Arduino Uno-style board:

- near 0 means the input is close to 0V
- near 512 means the input is near the middle of the range
- near 1023 means the input is close to the reference voltage

### Example 2 — Anti-Pattern: Treating Raw Reading as Voltage

Weak assumption:

```text
Analog reading = 612, so the voltage must be 612V.
```

Stronger interpretation:

```text
Analog reading = 612, which is a raw ADC value. It must be converted using the board's reference assumption before it can be discussed as a voltage estimate.
```

The stronger interpretation separates measurement format from physical meaning.

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Explain what the ADC returns when `analogRead()` is used.

#### B. Technical Exercise

Print the raw ADC value.

#### C. Engineering Interpretation

Explain why the raw value is still useful even before it is converted.

#### D. Evidence to Save

Save the output sample in:

```text
evidence/serial_monitor_output_capture.md
```

### Level 2 — Intermediate

#### A. Concept Check

Explain why the reading should change when the potentiometer moves.

#### B. Technical Exercise

Turn the potentiometer and observe the number change.

#### C. Engineering Interpretation

Explain what the changing value suggests about the input path.

#### D. Evidence to Save

Save the observation in:

```text
evidence/serial_monitor_output_capture.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain what the middle of the ADC range represents conceptually.

#### B. Technical Exercise

Describe what the middle of the range should mean physically.

#### C. Engineering Interpretation

Explain how that interpretation helps define the NORMAL zone later in the lab.

#### D. Evidence to Save

Save the explanation in:

```text
docs/adc_voltage_notes.md
```

### Level 4 — Expert

#### A. Concept Check

Explain why ADC range and reference assumptions matter.

#### B. Technical Exercise

Explain why the same raw value might map differently on boards with different ADC ranges.

#### C. Engineering Interpretation

Explain why documenting the board assumption protects the project from misleading conclusions.

#### D. Evidence to Save

Save the reasoning in:

```text
docs/adc_voltage_notes.md
```

## 13. Apply This Session to the Weekly Lab

Use the analog input to create a signal that changes continuously so the Serial Sensor Console has data worth interpreting.

## 14. Required Evidence

Save analog interpretation notes in:

- `docs/adc_voltage_notes.md`
- `evidence/serial_monitor_output_capture.md`

## 15. Validation Checklist

- Does the raw value change when the potentiometer moves?
- Is the chosen analog pin documented?
- Is the board-specific ADC assumption documented?
- Can the intern explain what the raw value represents?

## 16. Common Mistakes

- Treating the ADC number as if it were already a voltage value.
- Forgetting that different boards can use different ranges.
- Assuming a changing value is meaningful without documenting the interpretation.

## 17. Consequences of Misuse or Misunderstanding

If the intern misreads the ADC value, the voltage estimate and state classification can both be wrong.

That causes debugging confusion later in the week.

## 18. Mentor or Self-Review Questions

1. What does an ADC value represent?
2. Why is the reading not already in volts?
3. What range does your board use?
4. What physical change causes the number to move?

## 19. Reflection Prompt

What changed in your understanding once you stopped thinking of the analog reading as "just a random number"?

## 20. Interview Explanation

> I used the ADC reading as the raw measurement layer of the system, then documented how that numeric value related to the physical input voltage and later interpretation logic.

## 21. Completion Criteria

This session is complete when the intern can read a changing analog value, explain what it represents, and document the relevant board assumption.

## 22. Closing Mentor Note

Raw data is only the first step.

Good engineers do not stop at collecting numbers. They explain what the numbers mean.