# Session 02 — Hardware Bring-Up, Voltage Compatibility, and Board Assumptions

## 1. Session Mission

Learn how to verify power, pin, and board assumptions before energizing the interface module.

## 2. What This Concept Means

Hardware bring-up is the first disciplined attempt to power, connect, and validate a device on the real board.

It is not a guess-based trial.

It is a planned validation step that starts with assumptions and checks them before damage or confusion occurs.

## 3. Why This Matters

A device can fail for reasons that have nothing to do with the code.

Wrong voltage, wrong SDA or SCL pins, or unclear board assumptions can break the bring-up before the first useful diagnostic appears.

## 4. Historical or Origin Context

Bring-up has always been a major stage in hardware and embedded work because the first moments of power and communication reveal whether the design assumptions were valid.

That is still true in modern prototyping.

## 5. Professional Context

Bring-up discipline matters because interface failures are often caused by assumptions that were never written down.

| Field | Example of bring-up discipline |
|---|---|
| Embedded prototyping | Confirm board voltage and device requirements before powering the module. |
| Robotics | Verify sensor power rails and board pin usage before combining devices into a larger system. |
| Test engineering | Record configuration assumptions so another reviewer can reproduce the same setup. |
| Controls labs | Confirm the controller and module share compatible logic and power levels. |
| Product validation | Use a documented bring-up checklist so failures can be traced to configuration rather than memory. |

## 6. Core Vocabulary

- `bring-up` — The first controlled validation of a hardware module on a real system.
- `voltage compatibility` — Whether the board and module can safely operate together.
- `board assumption` — A documented expectation about pins, power, address, or interface behavior.
- `logic level` — The voltage level used to represent digital signals.
- `power rail` — A voltage source line such as 3.3V or 5V.

## 7. Beginner-Friendly Explanation

Before the module is powered, the intern should know:

1. what voltage the board provides
2. what voltage the module expects
3. which pins carry the interface signals
4. what could go wrong if those assumptions are wrong

## 8. Engineering-Level Explanation

Bring-up is a constraint-checking exercise.

The engineer must validate electrical compatibility, signal mapping, and software expectations before blaming the library or the code.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

Use this bring-up workflow:

```text
Check board voltage → Check module voltage → Check signal pins → Check required pull-ups or defaults → Document assumptions → Power the device → Observe startup behavior
```

## 10. Line-by-Line or Part-by-Part Explanation

`board voltage`  
What the microcontroller provides.

`module voltage`  
What the peripheral expects or tolerates.

`signal pins`  
Which pins carry SDA, SCL, chip select, or other relevant lines.

`document assumptions`  
Write down what you believe before powering the device.

## 11. Guided Examples

### Example 1 — Safe Bring-Up Planning

```text
Board: Arduino Uno
Interface: I2C
Assumption: SDA = A4, SCL = A5
Module voltage: 3.3V or 5V tolerant according to documentation
```

### Example 2 — Board Assumptions Note

```text
Using an ESP32 means SDA and SCL may not match Arduino Uno defaults, so the project must document the exact pins selected.
```

### Example 3 — Anti-Pattern: Power First, Check Later

Weak approach:

```text
Connect the device quickly, apply power, and only then search for voltage or pin details if it does not work.
```

Stronger approach:

```text
Document voltage and pin assumptions before the first power-up so the bring-up starts from a safe, reviewable baseline.
```

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Explain what hardware bring-up means.

#### B. Technical Exercise

Write the selected board voltage and module voltage expectations.

#### C. Engineering Interpretation

Explain why voltage mismatch is more serious than a minor code error.

#### D. Evidence to Save

Save the notes in:

```text
docs/board_assumptions.md
```

### Level 2 — Intermediate

#### A. Concept Check

Explain what a board assumption is.

#### B. Technical Exercise

Record the assumed interface pins for the selected board.

#### C. Engineering Interpretation

Explain how writing those assumptions down helps later debugging.

#### D. Evidence to Save

Save the assumptions in:

```text
docs/board_assumptions.md
docs/pin_map.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain why bring-up problems are not always software problems.

#### B. Technical Exercise

List three things that could fail before the library logic ever runs.

#### C. Engineering Interpretation

Explain which of those three risks is most likely in your selected setup.

#### D. Evidence to Save

Save the reasoning in:

```text
docs/board_assumptions.md
```

### Level 4 — Expert

#### A. Concept Check

Explain how board-specific defaults change the bring-up process.

#### B. Technical Exercise

Compare the assumptions for Arduino Uno and ESP32 for the chosen interface.

#### C. Engineering Interpretation

Explain why a reviewer should be able to reconstruct your bring-up assumptions without asking you.

#### D. Evidence to Save

Save the comparison in:

```text
weekly_report.md
docs/board_assumptions.md
```

## 13. Apply This Session to the Weekly Lab

Before wiring the module, record the power, pin, and interface assumptions for the actual board and device that will be used.

## 14. Required Evidence

Save the bring-up planning proof in:

- `docs/board_assumptions.md`
- `docs/pin_map.md`

## 15. Validation Checklist

- Is the board voltage documented?
- Is the module voltage expectation documented?
- Are the expected signal pins documented?
- Can the intern explain what assumption would be tested first if the module was not detected?

## 16. Common Mistakes

- Assuming Arduino and ESP32 use the same default interface pins.
- Powering the device before checking the module requirements.
- Trusting memory instead of writing down the assumptions.

## 17. Consequences of Misuse or Misunderstanding

Weak bring-up discipline creates hardware risk and leads to wasted debugging time because the team does not know what was assumed at the start.

## 18. Mentor or Self-Review Questions

1. What voltage assumptions did you document?
2. Which interface pins are you using?
3. What would you check first if the module did not respond?
4. Why is bring-up documentation not optional?

## 19. Reflection Prompt

What assumption in your setup would have been easy to skip, and why is it worth documenting anyway?

## 20. Interview Explanation

> In Week 03, I treated interface setup as a bring-up problem, so I documented power and pin assumptions before powering the module and used that record to guide the first hardware test.

## 21. Completion Criteria

This session is complete when the intern documents the board and module assumptions clearly enough that another reviewer could recreate the setup safely.

## 22. Closing Mentor Note

Most early bring-up pain comes from undocumented assumptions.

If your assumptions are written down, your debugging becomes much stronger.