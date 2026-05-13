# Session 01 — Microcontroller Interfaces: GPIO, UART, I2C, and SPI

## 1. Session Mission

Understand the major interface families used in embedded systems and explain why one interface is selected instead of another.

## 2. What This Concept Means

Microcontrollers communicate through multiple interface types.

Some are simple single-signal controls, and others are shared communication buses for devices such as sensors, displays, or memory components.

## 3. Why This Matters

Choosing or understanding the wrong interface creates wiring errors, bad assumptions, and confusing bring-up failures.

This week depends on knowing what kind of signals the board is expected to exchange with the device.

## 4. Historical or Origin Context

As embedded systems grew more complex, designers needed standard ways to exchange data with peripherals.

GPIO stayed useful for simple control, while protocols such as UART, I2C, and SPI made device-to-device communication more practical.

## 5. Professional Context

Different interfaces appear in different engineering contexts because the system needs and constraints are different.

| Field | Example of interface use |
|---|---|
| Embedded product bring-up | Use GPIO for status control and I2C or SPI for sensor or display communication. |
| Robotics | Combine GPIO for simple triggers with serial buses for IMUs, displays, or motor support electronics. |
| Test engineering | Use UART diagnostics to inspect live state while the product exercises I2C or SPI devices. |
| Industrial controls | Use discrete inputs and outputs for control states while interface buses connect to smarter modules. |
| Prototyping labs | Select an interface based on pin count, library support, speed, and ease of debugging. |

## 6. Core Vocabulary

- `GPIO` — General-purpose digital input and output.
- `UART` — Serial communication method commonly used for diagnostics or device communication.
- `I2C` — Two-wire bus using SDA and SCL.
- `SPI` — Higher-speed serial interface using multiple dedicated signal lines.
- `bus` — A shared communication path used by multiple devices.
- `peripheral` — A device connected to the microcontroller.

## 7. Beginner-Friendly Explanation

Interfaces are the rules and signal paths that let the board talk to other hardware.

GPIO is the simplest because it is usually just on or off.

I2C, UART, and SPI are more structured because they move data between devices.

## 8. Engineering-Level Explanation

Each interface has tradeoffs in wiring complexity, number of signals, speed, device sharing, and debugging behavior.

This week focuses on interface reasoning as much as interface usage.

The intern should be able to explain why the chosen interface made sense for the selected module.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

Use this interface selection workflow:

```text
Identify device type → Identify required signals → Check board support → Check voltage assumptions → Check library support → Choose the cleanest valid interface path
```

## 10. Line-by-Line or Part-by-Part Explanation

`GPIO`  
Used for simple digital input or output behavior.

`UART`  
Useful for serial communication, often between the board and a computer or other serial device.

`I2C`  
Uses SDA and SCL, usually with device addressing on a shared bus.

`SPI`  
Uses more wires but often supports faster communication and explicit chip selection.

## 11. Guided Examples

### Example 1 — Reasonable Interface Selection

If the intern chooses an I2C OLED or sensor module, the interface may be appropriate because:

1. only a small number of wires are needed
2. common libraries already exist
3. startup diagnostics can confirm device detection

### Example 2 — GPIO vs Interface Bus

An LED can be controlled with GPIO because it only needs a digital output state.

A display module often needs I2C or SPI because it must receive structured data.

### Example 3 — Anti-Pattern: Choosing the Module Before Understanding the Interface

Weak approach:

```text
Pick a random module first and hope the board, pins, voltage, and library path all work together.
```

Stronger approach:

```text
Choose the module after checking interface type, required pins, voltage assumptions, and library support.
```

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Explain what GPIO is.

#### B. Technical Exercise

List the four interface families used in this session.

#### C. Engineering Interpretation

Explain why GPIO and I2C are not interchangeable.

#### D. Evidence to Save

Save the notes in:

```text
weekly_report.md
```

### Level 2 — Intermediate

#### A. Concept Check

Explain the role of UART in this week even if the main device uses I2C.

#### B. Technical Exercise

Write one sentence describing how UART, I2C, and GPIO each appear in the Week 03 lab.

#### C. Engineering Interpretation

Explain why startup diagnostics still matter even when the main device uses a different interface bus.

#### D. Evidence to Save

Save the explanation in:

```text
README.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain one tradeoff between I2C and SPI.

#### B. Technical Exercise

Describe why the selected module's interface fits this week's project.

#### C. Engineering Interpretation

Explain how the interface choice affects wiring and troubleshooting complexity.

#### D. Evidence to Save

Save the reasoning in:

```text
docs/interface_table.md
```

### Level 4 — Expert

#### A. Concept Check

Explain why the same board may use several interfaces in one project.

#### B. Technical Exercise

Compare the chosen interface against one alternative the intern did not use.

#### C. Engineering Interpretation

Explain why the final choice was more practical for Week 03 bring-up.

#### D. Evidence to Save

Save the comparison in:

```text
weekly_report.md
```

## 13. Apply This Session to the Weekly Lab

Choose the interface module for the week and explain why its interface fits the board, the wiring limits, and the documentation burden.

## 14. Required Evidence

Save the interface reasoning in:

- `README.md`
- `docs/interface_table.md`

## 15. Validation Checklist

- Can the intern explain the difference between GPIO, UART, I2C, and SPI?
- Is the chosen interface documented clearly?
- Does the explanation match the selected module?
- Can the intern explain why that interface makes sense for the lab?

## 16. Common Mistakes

- Treating all interfaces as if they work the same way.
- Picking a module without checking how it communicates.
- Assuming that a working library removes the need to understand the interface.

## 17. Consequences of Misuse or Misunderstanding

Weak interface reasoning causes confusing wiring, wrong pin assumptions, and avoidable bring-up failures later in the week.

## 18. Mentor or Self-Review Questions

1. Which interface did you choose and why?
2. How does GPIO differ from I2C?
3. Why is UART still relevant this week?
4. What tradeoff would make SPI more appropriate in some projects?

## 19. Reflection Prompt

What changed in your thinking once you stopped seeing the module as "just another part" and started seeing it as an interface problem?

## 20. Interview Explanation

> In Week 03, I learned to treat device integration as an interface decision, not only a wiring step, and I documented why the selected interface fit the project constraints.

## 21. Completion Criteria

This session is complete when the intern can explain the chosen interface, compare it against at least one other interface, and connect that reasoning to the Week 03 lab.

## 22. Closing Mentor Note

Strong embedded work starts before the first wire is connected.

It starts when the engineer understands what kind of communication the system actually needs.