# Session 05 — Structured Code and Functions

## 1. Session Mission

Learn how to organize the program into functions so the logic is readable, reusable, and easier to debug.

## 2. What This Concept Means

Functions break a program into smaller parts with clear responsibilities.

Instead of placing everything inside `loop()`, the intern can separate reading, interpreting, and reporting behavior.

## 3. Why This Matters

As soon as the program reads multiple inputs and prints multiple outputs, the code can become messy.

Functions make the design easier to understand and easier to explain.

## 4. Historical or Origin Context

As software systems grew, engineers needed ways to divide problems into smaller units.

Functions became one of the basic tools for making code maintainable and reviewable.

## 5. Professional Context

Functions matter in professional engineering work because they make technical logic easier to review, modify, and defend.

| Field | Example of why functions matter |
|---|---|
| Embedded firmware | Separate sensor reading, conversion, control, and reporting logic so each behavior can be reviewed safely. |
| Test engineering | Reuse the same validation step across multiple test cases without copying the code repeatedly. |
| Robotics | Keep movement logic, sensor logic, and safety checks in separate code blocks. |
| Controls and automation | Isolate threshold checks, alarms, and output commands so failures are easier to trace. |
| Lab automation | Reuse measurement and logging functions across repeated data-collection cycles. |

## 6. Core Vocabulary

- `function` — A named block of code that performs a task.
- `parameter` — An input passed into a function.
- `return value` — A result produced by a function.
- `responsibility` — The specific job a function should do.
- `maintainability` — How easy it is to understand and modify code later.

## 7. Beginner-Friendly Explanation

A function is like giving a repeated task a clear name.

Instead of rewriting the same logic everywhere, you write it once and call it when needed.

## 8. Engineering-Level Explanation

Good function design reduces coupling between parts of the program.

For this week, one function can read or convert the analog input while another can classify or print the result.

That separation makes both the logic and the debugging path clearer.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

Example function definitions:

```cpp
float estimateVoltage(int analogValue) {
  return analogValue * (5.0 / 1023.0);
}

const char* classifyAnalogValue(int analogValue) {
  if (analogValue < 341) return "LOW";
  if (analogValue < 682) return "NORMAL";
  return "HIGH";
}
```

## 10. Line-by-Line or Part-by-Part Explanation

`float estimateVoltage(int analogValue)`  
Defines a function that takes one raw reading and returns a voltage estimate.

`const char* classifyAnalogValue(int analogValue)`  
Defines a function that returns a readable text label for the range.

`return`  
Sends the result back to the calling code.

## 11. Guided Examples

### Example 1 — Function Set with Clear Roles

Possible function set for this week:

1. `estimateVoltage()`
2. `classifyAnalogValue()`
3. `isButtonPressed()`
4. `printStatusLine()`

Not all four are required, but at least two should appear.

### Example 2 — Anti-Pattern: One Large `loop()`

Weak pattern:

```cpp
void loop() {
  int analogValue = analogRead(A0);
  float voltage = analogValue * (5.0 / 1023.0);
  int buttonState = digitalRead(2);
  if (analogValue < 341) {
    Serial.print("LOW ");
  } else if (analogValue < 682) {
    Serial.print("NORMAL ");
  } else {
    Serial.print("HIGH ");
  }
  Serial.println(buttonState);
}
```

Stronger pattern:

```cpp
void loop() {
  int analogValue = analogRead(A0);
  float voltage = estimateVoltage(analogValue);
  bool buttonPressed = isButtonPressed();
  printStatusLine(analogValue, voltage, classifyAnalogValue(analogValue), buttonPressed);
}
```

The stronger pattern is easier to read because each function does one clear job.

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Explain what a function is and why it is useful in firmware.

#### B. Technical Exercise

Create one function that returns a useful value.

#### C. Engineering Interpretation

Explain how that function reduces confusion in the main program flow.

#### D. Evidence to Save

Save the code in:

```text
code/serial_sensor_console/serial_sensor_console.ino
```

### Level 2 — Intermediate

#### A. Concept Check

Explain why two different functions should have different responsibilities.

#### B. Technical Exercise

Create a second function with a different responsibility.

#### C. Engineering Interpretation

Explain how separating responsibilities helps debugging.

#### D. Evidence to Save

Save the updated code and notes in:

```text
code/serial_sensor_console/serial_sensor_console.ino
docs/function_design_notes.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain what it means for a function to have one main job.

#### B. Technical Exercise

Review your existing functions and identify whether any of them do too much.

#### C. Engineering Interpretation

Explain which function would be hardest to debug if it mixed reading, interpreting, and printing logic together.

#### D. Evidence to Save

Save the reasoning in:

```text
docs/function_design_notes.md
```

### Level 4 — Expert

#### A. Concept Check

Explain why a messy `loop()` becomes a review and maintenance risk.

#### B. Technical Exercise

Refactor a messy `loop()` so the behavior becomes easier to follow.

#### C. Engineering Interpretation

Explain how the refactor improved readability, reviewability, or testability.

#### D. Evidence to Save

Save the final refactored code and notes in:

```text
code/serial_sensor_console/serial_sensor_console.ino
docs/function_design_notes.md
```

## 13. Apply This Session to the Weekly Lab

Use functions to separate:

1. input reading or conversion
2. classification logic
3. button interpretation
4. serial reporting

## 14. Required Evidence

Save the structure notes in:

- `docs/function_design_notes.md`
- `code/serial_sensor_console/serial_sensor_console.ino`

## 15. Validation Checklist

- Are at least two custom functions present?
- Does each function have a clear job?
- Is `loop()` more readable because of the functions?
- Can the intern explain why the design is easier to debug?

## 16. Common Mistakes

- Creating functions with vague names.
- Making one function do too many unrelated jobs.
- Copying and pasting repeated logic instead of organizing it.

## 17. Consequences of Misuse or Misunderstanding

Unstructured code becomes harder to review, harder to modify, and harder to defend in a mentor conversation.

## 18. Mentor or Self-Review Questions

1. Why did you create these functions?
2. What does each function return?
3. Which function would you inspect first if the output was wrong?
4. How did the functions improve readability?

## 19. Reflection Prompt

What part of your code became clearer once you separated it into functions?

## 20. Interview Explanation

> I used functions to separate reading, interpretation, and reporting logic so the code was easier to debug and easier for another engineer to review.

## 21. Completion Criteria

This session is complete when the intern uses at least two custom functions and can explain each function's purpose clearly.

## 22. Closing Mentor Note

Readable code is not a cosmetic improvement.

It is a practical engineering advantage because it reduces confusion when something goes wrong.