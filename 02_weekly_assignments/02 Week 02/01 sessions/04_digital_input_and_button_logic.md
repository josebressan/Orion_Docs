# Session 04 — Digital Input and Button Logic

## 1. Session Mission

Learn how to read a reliable digital input and explain why button wiring logic matters.

## 2. What This Concept Means

Digital input uses two logical states, often read as HIGH or LOW.

A button is a simple way to practice digital input, but it must be wired and interpreted carefully.

## 3. Why This Matters

Buttons often create beginner confusion because the reading can appear inverted or unstable.

This is not a small detail.

It is an engineering reasoning problem about signal definition.

## 4. Historical or Origin Context

Digital logic became powerful because it reduced complex behavior into reliable discrete states.

But discrete systems only work well when the signal is defined clearly and not left floating.

## 5. Professional Context

Digital input logic appears anywhere an engineering system has to decide whether a discrete condition is active or inactive.

| Field | Example of digital input logic |
|---|---|
| Robotics | Read end-stop switches and safety interlocks before movement continues. |
| Controls and automation | Detect enable, disable, and operator panel button states. |
| Embedded products | Interpret buttons, lid switches, or trigger signals from external hardware. |
| Test fixtures | Detect whether a part is inserted, clamped, or ready for the next step. |
| Safety systems | Confirm whether a door, cover, or guard condition is open or closed. |

## 6. Core Vocabulary

- `digital input` — A signal interpreted as one of two logical states.
- `HIGH` — A high logic level.
- `LOW` — A low logic level.
- `pull-up` — A method that holds the input high by default.
- `pull-down` — A method that holds the input low by default.
- `floating input` — An undefined input that can change unpredictably.

## 7. Beginner-Friendly Explanation

The board needs a stable default state.

If the button wiring does not provide one, the input can behave randomly.

## 8. Engineering-Level Explanation

Digital inputs must be biased to a known state when the button is not actively changing the signal.

This bias is created by pull-up or pull-down logic.

The program must then interpret the signal correctly based on that wiring choice.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

Common internal pull-up syntax:

```cpp
pinMode(buttonPin, INPUT_PULLUP);
```

Common read logic:

```cpp
int buttonState = digitalRead(buttonPin);
bool buttonPressed = buttonState == LOW;
```

## 10. Line-by-Line or Part-by-Part Explanation

`pinMode(buttonPin, INPUT_PULLUP);`  
Uses the board's internal pull-up resistor.

`digitalRead(buttonPin)`  
Reads the logic state.

`buttonState == LOW`  
If using `INPUT_PULLUP`, a pressed button may read as LOW because the button connects the pin to ground.

## 11. Guided Examples

### Example 1 — Internal Pull-Up Logic

Example 1: internal pull-up

- unpressed button → HIGH
- pressed button → LOW

### Example 2 — External Pull-Down Logic

Example 2: external pull-down

- unpressed button → LOW
- pressed button → HIGH

### Example 3 — Anti-Pattern: Assuming Pressed Always Means HIGH

Weak assumption:

```text
If the button is pressed, the input must always read HIGH.
```

Stronger reasoning:

```text
The meaning of PRESSED depends on the chosen pull-up or pull-down wiring logic, so the firmware must interpret the raw state in context.
```

The stronger reasoning prevents inverted button logic bugs.

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Explain what a digital input is.

#### B. Technical Exercise

Read the button state and print HIGH or LOW.

#### C. Engineering Interpretation

Explain why this is still only a raw logic reading and not yet a human-friendly state.

#### D. Evidence to Save

Save the raw button output in:

```text
evidence/serial_monitor_output_capture.md
```

### Level 2 — Intermediate

#### A. Concept Check

Explain why PRESSED and RELEASED are easier to review than HIGH and LOW.

#### B. Technical Exercise

Print PRESSED or RELEASED instead of raw logic.

#### C. Engineering Interpretation

Explain how the improved label helps a mentor interpret the project faster.

#### D. Evidence to Save

Save the labeled output in:

```text
evidence/serial_monitor_output_capture.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain what causes button logic to appear inverted.

#### B. Technical Exercise

Explain why the logic may appear inverted.

#### C. Engineering Interpretation

Explain how the selected wiring choice changes software meaning.

#### D. Evidence to Save

Save the reasoning in:

```text
README.md
docs/debugging_notes.md
```

### Level 4 — Expert

#### A. Concept Check

Explain what a floating input is.

#### B. Technical Exercise

Explain what a floating input is and why it causes unreliable behavior.

#### C. Engineering Interpretation

Explain why undefined signal states create false debugging conclusions.

#### D. Evidence to Save

Save the explanation in:

```text
docs/debugging_notes.md
```

## 13. Apply This Session to the Weekly Lab

Decide whether the button will use internal pull-up or external pull-down logic, then document the decision in the README and wiring diagram.

## 14. Required Evidence

Save the input logic proof in:

- `README.md`
- `diagrams/wiring_diagram.png`
- `evidence/serial_monitor_output_capture.md`

## 15. Validation Checklist

- Is the default button state stable?
- Is the wiring logic documented?
- Does the serial output use human-readable button labels?
- Can the intern explain why pressed may map to LOW or HIGH?

## 16. Common Mistakes

- Forgetting to define pull-up or pull-down behavior.
- Assuming pressed always means HIGH.
- Treating unstable button readings as random bad luck instead of wiring logic.

## 17. Consequences of Misuse or Misunderstanding

Incorrect button logic causes false input reports and can make the rest of the program look broken even when the main structure is correct.

## 18. Mentor or Self-Review Questions

1. Which wiring logic did you choose?
2. Why is the default state stable?
3. Why might PRESSED map to LOW?
4. How does the serial output confirm correct behavior?

## 19. Reflection Prompt

What assumption did you make about buttons before this session, and what changed after you worked through the logic?

## 20. Interview Explanation

> I documented the digital input logic explicitly because the button state depends on whether the circuit uses pull-up or pull-down behavior, and that decision changes how the firmware interprets the signal.

## 21. Completion Criteria

This session is complete when the intern can wire a stable button input, read it correctly, and explain the selected logic choice.

## 22. Closing Mentor Note

Many bugs that look like software bugs are actually signal-definition bugs.

Reliable digital logic begins with a clearly defined default state.