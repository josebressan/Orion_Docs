# Session 04 — I2C Wiring, SDA, SCL, Addresses, and Device Detection

## 1. Session Mission

Learn how to wire an I2C device, reason about SDA and SCL, understand addresses, and verify whether the device is actually detected.

## 2. What This Concept Means

I2C uses two main communication lines, SDA and SCL, plus power and ground.

The bus also uses device addresses so the controller knows which peripheral it is talking to.

## 3. Why This Matters

An I2C module that is powered but not detected can look like a code problem, a wiring problem, or an address problem.

The intern needs a structured way to separate those causes.

## 4. Historical or Origin Context

I2C became popular because it reduces wire count and allows multiple devices to share a bus, but that convenience comes with the need to understand addresses and bus assumptions.

## 5. Professional Context

I2C is common because it is efficient and widely supported.

| Field | Example of I2C use |
|---|---|
| Sensor integration | Connect environmental, motion, or pressure sensors to the controller with a shared bus. |
| Display integration | Drive OLED or LCD modules with only a few lines. |
| Robotics | Connect IMUs and small displays on limited pin-count systems. |
| Prototyping labs | Bring up low-pin-count modules quickly while keeping diagnostics visible. |
| Educational hardware | Use device addresses to teach real bus-based communication rather than only direct GPIO control. |

## 6. Core Vocabulary

- `SDA` — Serial data line.
- `SCL` — Serial clock line.
- `address` — The device identifier used on the I2C bus.
- `device detection` — The process of confirming the device responds on the expected bus and address.
- `pull-up` — A resistor arrangement often used to hold I2C lines high when idle.

## 7. Beginner-Friendly Explanation

I2C works only when the controller and the device agree on the same two signal lines and the correct device address.

If either assumption is wrong, the module may appear dead even when it is powered.

## 8. Engineering-Level Explanation

I2C bring-up depends on more than the library call.

It depends on correct power, correct bus wiring, correct pin selection, compatible pull-up behavior, and the correct device address or detection path.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

Use this I2C bring-up workflow:

```text
Confirm power → Confirm SDA/SCL pins → Confirm address expectation → Initialize the bus → Attempt detection → Print detection result → Read device data if detected
```

## 10. Line-by-Line or Part-by-Part Explanation

`SDA`  
Carries the data on the bus.

`SCL`  
Carries the clock used to synchronize communication.

`address`  
Identifies the target device on the bus.

`detection`  
Confirms that the device actually responds when the controller checks for it.

## 11. Guided Examples

### Example 1 — Expected I2C Signal Set

```text
3.3V or 5V → module power
GND → module ground
SDA → data line
SCL → clock line
```

### Example 2 — Detection Reasoning

If the diagnostics show that the device was not found, likely causes include:

1. wrong SDA or SCL pins
2. wrong address assumption
3. bad wiring
4. library or initialization issue

### Example 3 — Anti-Pattern: Assuming the Library Guarantees Detection

Weak approach:

```text
Install the library, upload the example, and assume the device is wired correctly if the code compiles.
```

Stronger approach:

```text
Use the library as one part of the bring-up, but still verify power, address, pin mapping, and detection diagnostics explicitly.
```

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Explain what SDA and SCL do.

#### B. Technical Exercise

Identify the SDA and SCL pins for the selected board.

#### C. Engineering Interpretation

Explain why swapping those assumptions would break the bring-up.

#### D. Evidence to Save

Save the mapping in:

```text
docs/pin_map.md
```

### Level 2 — Intermediate

#### A. Concept Check

Explain what an I2C address is.

#### B. Technical Exercise

Record the expected address or detection method for the selected device.

#### C. Engineering Interpretation

Explain why the address matters even when the wiring seems correct.

#### D. Evidence to Save

Save the address note in:

```text
docs/library_setup_notes.md
docs/board_assumptions.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain what device detection should prove.

#### B. Technical Exercise

Describe what the startup diagnostics should print when the device is detected and when it is not detected.

#### C. Engineering Interpretation

Explain why explicit detection output is better than silent failure.

#### D. Evidence to Save

Save the detection plan in:

```text
evidence/serial_diagnostics_capture.md
```

### Level 4 — Expert

#### A. Concept Check

Explain why a non-detected device does not automatically prove the library is wrong.

#### B. Technical Exercise

Write a short failure-analysis note listing the most likely detection failure causes in the correct order.

#### C. Engineering Interpretation

Explain which cause you would test first and why.

#### D. Evidence to Save

Save the note in:

```text
docs/debugging_notes.md
```

## 13. Apply This Session to the Weekly Lab

Use the selected device, map the I2C signals, document the expected address, and plan the startup detection messages before the full reading loop is built.

## 14. Required Evidence

Save the I2C reasoning in:

- `docs/pin_map.md`
- `docs/library_setup_notes.md`
- `evidence/serial_diagnostics_capture.md`

## 15. Validation Checklist

- Are SDA and SCL documented correctly for the selected board?
- Is the address or detection method documented?
- Does the planned startup output distinguish detected from not detected states?
- Can the intern explain the first troubleshooting step if the device is not found?

## 16. Common Mistakes

- Assuming Arduino and ESP32 use the same I2C defaults.
- Ignoring the device address.
- Treating a compiling example as proof that the hardware path is correct.

## 17. Consequences of Misuse or Misunderstanding

Weak I2C reasoning creates misleading debugging paths and often causes the intern to blame the library before checking the more likely wiring or address problems.

## 18. Mentor or Self-Review Questions

1. What do SDA and SCL do?
2. What address or detection method are you using?
3. What would the startup diagnostics show if the device is missing?
4. Which failure cause would you test first?

## 19. Reflection Prompt

What part of I2C felt most abstract at first, and what made it more understandable during the bring-up process?

## 20. Interview Explanation

> In Week 03, I treated I2C device integration as a bring-up and detection problem, so I documented pins, address assumptions, and the exact startup behavior that proved whether the module was responding.

## 21. Completion Criteria

This session is complete when the intern can explain the I2C signal path, the address or detection method, and the purpose of the startup diagnostics.

## 22. Closing Mentor Note

Do not let the library hide the interface from you.

If you understand the bus, your debugging becomes much more effective.