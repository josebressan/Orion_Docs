# Session 13 — Arduino Code Structure

> ORION rule: do not treat this as a definition-only topic. Learn it, practice it, apply it, validate it, document it, and explain it like an intern.

---

## 1. Session Mission

The mission of this session is to teach the intern how to structure Arduino code so it is readable, maintainable, and reviewable.

In Week 01, code structure matters because the LED Status Controller is not only supposed to work. It should also be understandable to another reviewer.

---

## 2. What This Concept Means

An Arduino program is commonly called a sketch.

It usually includes two required functions:

```cpp
void setup() {
  // runs once
}

void loop() {
  // runs repeatedly
}
```

Code structure means organizing the sketch so that the reader can understand what each part does and why it exists.

---

## 3. Why This Matters

Understanding code structure prevents copy-and-paste programming.

If the intern only pastes commands without understanding the layout, it becomes harder to:

- troubleshoot
- modify behavior safely
- explain the code in a review
- maintain the project later

Well-structured code communicates engineering intent.

---

## 4. Historical or Origin Context

Arduino's simplified sketch model became popular because it gave beginners a direct entry point into embedded programming without the full complexity of low-level toolchains.

That simplicity is helpful, but it can also hide an important lesson: even small embedded programs still benefit from strong structure, meaningful names, and maintainable organization.

---

## 5. Professional Context

Code structure matters in all professional software and firmware environments.

Engineers care about:

- clear naming
- understandable control flow
- maintainable constants
- readable comments
- reproducible behavior
- reviewable logic

In Week 01, the sketch may be small, but the professional habit is the same as in larger systems: make the code understandable to someone other than yourself.

---

## 6. Core Vocabulary

| Term | Meaning | Week 01 Example |
|---|---|---|
| Sketch | Arduino program file. | `led_status_controller.ino` |
| `setup()` | Function that runs once at startup. | Configure pin modes |
| `loop()` | Function that runs repeatedly. | Blink LED behavior |
| Constant | Named value that should not change. | `const int statusLedPin = 8;` |
| Variable name | Identifier that explains meaning. | `activityLedPin` |
| Comment | Explanatory text in code. | Header or purpose note |
| Maintainability | How easy code is to update safely. | Named timing values |
| Readability | How easy code is to understand. | Clear function layout |

---

## 7. Beginner-Friendly Explanation

Code structure is the difference between instructions that only a computer can run and instructions that a human reviewer can also understand.

For Arduino, the first structural rule is simple:

- `setup()` is for one-time startup work
- `loop()` is for repeated behavior

After that, the intern should make names and comments do useful work.

---

## 8. Engineering-Level Explanation

Good code structure separates:

1. configuration from repeated behavior
2. stable values from changing actions
3. meaning from raw numbers
4. logic from confusion

For the Week 01 lab, strong structure means the sketch should make it obvious:

- which pins are used
- what timing values control behavior
- what each LED is supposed to represent
- where a reviewer should look to understand the main behavior

---

## 9. Core Syntax, Rule, or Workflow

Use this basic code-structure workflow:

```text
Define meaningful constants → Configure hardware in setup() → Write repeated behavior in loop() → Comment important intent → Keep values readable and reviewable
```

Core commands:

| Command | Meaning |
|---|---|
| `const int ledPin = 8;` | Creates a named pin constant |
| `pinMode(ledPin, OUTPUT);` | Configures a pin as output |
| `digitalWrite(ledPin, HIGH);` | Sets the pin HIGH |
| `digitalWrite(ledPin, LOW);` | Sets the pin LOW |
| `delay(1000);` | Pauses execution for 1000 ms |

---

## 10. Line-by-Line or Part-by-Part Explanation

```cpp
const int statusLedPin = 8;
const int activityLedPin = 9;

void setup() {
  pinMode(statusLedPin, OUTPUT);
  pinMode(activityLedPin, OUTPUT);
}

void loop() {
  digitalWrite(statusLedPin, HIGH);
  delay(1000);
  digitalWrite(statusLedPin, LOW);
  delay(1000);
}
```

Part-by-part explanation:

| Code Part | Purpose | Why It Matters |
|---|---|---|
| Pin constants | Give readable names to hardware connections | Prevents magic numbers |
| `setup()` | Initializes hardware configuration | Keeps startup logic separate |
| `pinMode(..., OUTPUT)` | Defines the intended pin role | Required for correct behavior |
| `loop()` | Repeats main control behavior | Makes continuous behavior explicit |
| `delay(1000)` | Controls timing | Makes state duration visible |

---

## 11. Guided Examples

### Example 1 — Poor Name vs Better Name

Poor:

```cpp
int x = 8;
```

Better:

```cpp
const int statusLedPin = 8;
```

### Example 2 — Named Timing Values

```cpp
const int statusOnTimeMs = 1000;
const int statusOffTimeMs = 1000;
```

This makes the code easier to review and easier to change later.

### Example 3 — Useful Comment

```cpp
// Blink the status LED to show the system is active.
```

Good comments explain intent, not only restate the command.

---

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Explain the difference between `setup()` and `loop()`.

#### B. Technical Exercise

Add comments that explain what `setup()` and `loop()` do.

#### C. Engineering Interpretation

Explain why separating startup work from repeated behavior matters.

#### D. Evidence to Save

Save the code in:

```text
code/led_status_controller/led_status_controller.ino
```

### Level 2 — Intermediate

#### A. Concept Check

Explain why variable names should describe engineering meaning.

#### B. Technical Exercise

Rename unclear variables to meaningful names.

#### C. Engineering Interpretation

Explain how better names improve review and debugging.

#### D. Evidence to Save

Save the updated code in:

```text
code/led_status_controller/led_status_controller.ino
```

### Level 3 — Advanced

#### A. Concept Check

Explain why pin assignments and timing values should be easy to find.

#### B. Technical Exercise

Add two LEDs and clearly document pin assignments and behavior.

#### C. Engineering Interpretation

Explain whether another person could understand the hardware behavior from the code alone.

#### D. Evidence to Save

Save the result in:

```text
README.md
code/led_status_controller/led_status_controller.ino
```

### Level 4 — Expert

#### A. Concept Check

Explain why named constants improve maintainability.

#### B. Technical Exercise

Refactor timing values into named constants and explain the change.

#### C. Engineering Interpretation

Explain how the refactor reduces risk when changing behavior later.

#### D. Evidence to Save

Save the reflection in:

```text
weekly_report.md
```

---

## 13. Apply This Session to the Weekly Lab

Apply this session to the Week 01 lab by doing the following:

1. use meaningful pin names
2. document timing values clearly
3. add useful comments that explain intent
4. separate setup logic from repeated loop behavior
5. make the sketch readable enough for mentor review

---

## 14. Required Evidence

Source code must include evidence of:

- meaningful variable names
- pin assignments
- timing logic
- useful comments

Save evidence in:

```text
code/led_status_controller/led_status_controller.ino
README.md
weekly_report.md
```

---

## 15. Validation Checklist

- [ ] `setup()` and `loop()` are used correctly.
- [ ] Pin names are meaningful.
- [ ] Timing values are readable.
- [ ] Comments explain intent where needed.
- [ ] The code is understandable without guessing what `x`, `y`, or `z` mean.
- [ ] The sketch supports reviewer understanding, not only execution.

---

## 16. Common Mistakes

- Using unclear variable names
- Hiding important behavior in raw numbers
- Adding comments that say nothing useful
- Mixing setup logic and repeated control logic carelessly
- Treating code as disposable instead of reviewable

---

## 17. Consequences of Misuse or Misunderstanding

Messy code makes troubleshooting and review harder.

If the code structure is weak:

- errors are harder to find
- behavior is harder to explain
- timing changes become riskier
- future reviewers waste time interpreting the sketch

---

## 18. Mentor or Self-Review Questions

1. Can a reviewer understand the sketch quickly?
2. Do the names communicate engineering meaning?
3. Are the timing values easy to find and change?
4. Do the comments explain intent rather than repeat syntax?
5. Would the code still make sense a week later?

---

## 19. Reflection Prompt

Write 150 to 250 words answering these questions together:

- How did better structure change the quality of your Arduino code?
- What part of the sketch became easier to explain after you improved names or comments?
- Why does maintainability matter even in a small beginner lab?

---

## 20. Interview Explanation

> “I used meaningful variable names, comments, and clear structure so the Arduino sketch could be reviewed and maintained. I treated the code as engineering documentation, not only as instructions for the board.”

Stronger version:

> “I organized the Arduino code so that configuration, behavior, timing, and pin purpose were easy to understand. That made the sketch easier to debug, explain, and extend, which is important in real embedded work.”

---

## 21. Completion Criteria

This session is complete when the intern can:

1. explain the roles of `setup()` and `loop()`
2. use meaningful names and useful comments
3. organize the sketch so behavior is easy to understand
4. explain why maintainability matters in embedded code
5. produce a reviewable Week 01 sketch

---

## 22. Closing Mentor Note

Code quality is often revealed by whether a small program feels clear or confusing.

Even simple embedded code should reflect engineering discipline.
