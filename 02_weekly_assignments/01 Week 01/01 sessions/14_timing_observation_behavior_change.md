# Session 14 — Timing, Observation, and Behavior Change

> ORION rule: do not treat this as a definition-only topic. Learn it, practice it, apply it, validate it, document it, and explain it like an intern.

---

## 1. Session Mission

The mission of this session is to teach the intern how timing values in code create visible changes in hardware behavior and why those changes must be observed and documented carefully.

In Week 01, timing is the link between milliseconds in code and blinking behavior in the real circuit.

---

## 2. What This Concept Means

Timing controls when events happen.

In Week 01, timing determines how long an LED stays ON and OFF.

Arduino `delay()` uses milliseconds.

```text
1000 ms = 1 second
500 ms = 0.5 seconds
200 ms = 0.2 seconds
```

Timing becomes meaningful when the intern connects the numeric value in code to the visible behavior in the hardware.

---

## 3. Why This Matters

Embedded systems are not only about what happens. They are also about when it happens.

Timing affects:

- status indicators
- sensor sampling
- communication timeouts
- control behavior
- alarms and user feedback

If the intern changes timing values without observing and documenting the result, the code becomes less useful as engineering evidence.

---

## 4. Historical or Origin Context

Timing has always been central to control systems and digital systems because real devices operate in time, not only in logic.

As embedded systems evolved, engineers had to think about delay, repetition, response time, and synchronization.

Even a simple LED blink exercise introduces that habit: a time value in code changes physical behavior in the world.

---

## 5. Professional Context

Timing matters in many engineering situations.

| Area | Timing Example |
|---|---|
| Embedded indicators | Blink patterns for different statuses |
| Robotics | Motor pulse timing and control loops |
| Sensor systems | Sampling intervals and update rates |
| Communication | Timeouts and retry behavior |
| Safety systems | Warning intervals and response timing |

In Week 01, timing appears in a visible and simple way, but the thinking skill scales to more advanced systems.

---

## 6. Core Vocabulary

| Term | Meaning | Week 01 Example |
|---|---|---|
| Timing | When an event happens or how long it lasts. | LED blink interval |
| Millisecond | One-thousandth of a second. | `500 ms` |
| Delay | Pause inserted into code execution. | `delay(1000)` |
| Period | One full cycle of repeating behavior. | ON plus OFF time |
| Observation | What was actually seen in the physical system. | Fast blink versus slow blink |
| Blocking | Preventing other code from running during a wait. | `delay()` pauses the program |
| Behavior change | Visible system response caused by code changes. | Short flash versus long blink |

---

## 7. Beginner-Friendly Explanation

Timing is what makes a device feel fast, slow, responsive, steady, or delayed.

If an LED turns on for one second and off for one second, the blink feels slow and even.

If it turns on for 200 milliseconds and off for 800 milliseconds, it feels more like a quick flash.

The key idea is simple:

> Small number changes in code can create clear behavior changes in hardware.

---

## 8. Engineering-Level Explanation

Timing values are part of the system design, not only part of the code syntax.

In the Week 01 lab, timing affects how a human observer interprets the LED output.

This matters because status behavior can communicate:

- normal operation
- warning state
- activity
- error condition

An engineer should therefore change timing deliberately, observe the resulting behavior, and record what changed.

---

## 9. Core Rule or Workflow

Use this timing workflow:

```text
Change one timing variable → Run the system → Observe the physical behavior → Record the result → Interpret what the behavior communicates
```

Do not change many timing values at once without recording what changed.

---

## 10. Line-by-Line or Part-by-Part Explanation

Consider these patterns:

```text
1000 ms ON / 1000 ms OFF = slow steady blink
500 ms ON / 500 ms OFF = faster blink
200 ms ON / 800 ms OFF = short flash with longer pause
```

Part-by-part explanation:

| Timing Pattern | Observation | Possible Interpretation |
|---|---|---|
| `1000/1000` | Slow regular blink | Calm normal status |
| `500/500` | Faster regular blink | More active or attention-grabbing |
| `200/800` | Brief flash, longer off | Pulse or event indication |

The code value alone is not the full story. The important engineering step is observing and interpreting the resulting physical behavior.

---

## 11. Guided Examples

### Example 1 — One LED, One Change

Change the blink from `1000/1000` to `500/500` and observe how the speed changes.

### Example 2 — Observation Table

| Timing | Observed Behavior |
|---|---|
| 1000/1000 | Slow blink |
| 500/500 | Faster blink |
| 200/800 | Short flash with longer pause |

### Example 3 — Two LEDs, Two Meanings

Use different timing patterns for two LEDs and explain what status each might represent.

---

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Explain what a millisecond is.

#### B. Technical Exercise

Change LED 1 from `1000/1000 ms` to `500/500 ms`.

#### C. Engineering Interpretation

Explain how the blink pattern changed.

#### D. Evidence to Save

Save the note in:

```text
test_logs/timing_observations.md
```

### Level 2 — Intermediate

#### A. Concept Check

Explain why timing values need to be recorded and not only changed.

#### B. Technical Exercise

Create a timing observation table with at least three patterns.

#### C. Engineering Interpretation

Explain what each pattern communicates to an observer.

#### D. Evidence to Save

Save the table in:

```text
test_logs/timing_observations.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain why two outputs might need different timing patterns.

#### B. Technical Exercise

Make LED 1 and LED 2 use different timing patterns.

#### C. Engineering Interpretation

Explain how a person could interpret each LED as a different status indicator.

#### D. Evidence to Save

Save the result in:

```text
README.md
test_logs/test_log.md
```

### Level 4 — Expert

#### A. Concept Check

Explain why `delay()` blocks the program.

#### B. Technical Exercise

Describe or implement a stretch version that uses `millis()` for more flexible timing.

#### C. Engineering Interpretation

Explain why blocking behavior becomes a design limitation in larger embedded systems.

#### D. Evidence to Save

Save the reflection in:

```text
weekly_report.md
```

---

## 13. Apply This Session to the Weekly Lab

Apply this session to the LED Status Controller by doing the following:

1. assign a timing pattern to each LED
2. observe the behavior after each timing change
3. record the observations in a table
4. explain what each pattern means
5. connect timing values in code to visible system behavior

---

## 14. Required Evidence

Save evidence in these exact files:

```text
test_logs/timing_observations.md
test_logs/test_log.md
code/led_status_controller/led_status_controller.ino
weekly_report.md
```

What this evidence proves:

- timing values were changed deliberately
- behavior changes were observed and recorded
- the intern can connect software timing to physical output

---

## 15. Validation Checklist

- [ ] Timing values are recorded clearly.
- [ ] Observed behavior is written, not assumed.
- [ ] At least three timing patterns are compared.
- [ ] The meaning of each pattern is explained.
- [ ] The intern can explain the limitation of `delay()`.

---

## 16. Common Mistakes

- Changing timing values without recording the result
- Writing only “it blinked faster” without specifics
- Confusing milliseconds with seconds
- Treating timing as decoration instead of behavior design
- Forgetting that `delay()` blocks the program

---

## 17. Consequences of Misuse or Misunderstanding

If timing is misunderstood:

- the system may feel slow or unresponsive
- behavior may be difficult to explain
- code changes may not be interpreted correctly
- the intern may miss why `delay()` becomes limiting in larger systems

In more advanced systems, poor timing reasoning can affect sensing, control, communication, and safety.

---

## 18. Mentor or Self-Review Questions

1. What changed physically when the timing changed?
2. How did you record the observation?
3. What does the timing pattern communicate to the user?
4. Why is `delay()` acceptable for Week 01 but limiting later?
5. How do you know the behavior changed because of timing and not a wiring issue?

---

## 19. Reflection Prompt

Write 150 to 250 words answering these questions together:

- How did changing milliseconds in code change the physical meaning of the LED behavior?
- Why is observation part of engineering evidence and not just a casual note?
- What timing-related limitation would matter more in a larger embedded project?

---

## 20. Interview Explanation

> “I modified timing values and observed how software timing changed physical LED behavior. I recorded the results in a timing log and used the comparison to explain how embedded software controls visible system output.”

Stronger version:

> “I treated timing as a design variable, not just a number in code. I changed one timing pattern at a time, recorded the observed behavior, and explained what each pattern communicated in the physical system.”

---

## 21. Completion Criteria

This session is complete when the intern can:

1. convert milliseconds into understandable timing behavior
2. change timing values deliberately
3. observe and record the resulting behavior clearly
4. explain how timing affects user-visible system output
5. describe why `delay()` becomes limiting in more advanced systems

---

## 22. Closing Mentor Note

Timing turns code into behavior over time.

When the intern learns to change timing deliberately and record the effect carefully, they start thinking more like an embedded engineer and less like someone only copying a blink example.
