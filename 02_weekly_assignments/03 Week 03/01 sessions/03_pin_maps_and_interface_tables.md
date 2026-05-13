# Session 03 — Pin Maps and Interface Tables

## 1. Session Mission

Learn how to document signal mapping before the project becomes hard to inspect.

## 2. What This Concept Means

A pin map shows how specific board pins connect to the device.

An interface table explains which signals move data, power, or control information between the board and the module.

## 3. Why This Matters

Many interface bugs happen because the wiring exists physically but the documentation does not exist logically.

The engineer needs both.

## 4. Historical or Origin Context

System diagrams, pin lists, and interface tables became standard engineering tools because hardware-software integration fails quickly when the signal definitions are only held in memory.

## 5. Professional Context

Signal mapping documents make projects more reviewable and more reproducible.

| Field | Example of pin and interface mapping use |
|---|---|
| Embedded bring-up | Check whether the board pins match the expected device signals before running code. |
| Robotics | Track which controller pins serve motors, sensors, displays, and safety inputs. |
| Test fixtures | Document interface direction so miswired fixtures are easier to diagnose. |
| Controls engineering | Clarify whether a signal is input, output, power, ground, clock, or data. |
| Product handoff | Help another engineer understand the signal plan without reverse-engineering the breadboard. |

## 6. Core Vocabulary

- `pin map` — A table showing the relationship between the board pin and the device signal.
- `interface table` — A table showing signal direction, interface type, and notes.
- `signal` — A named electrical connection or communication path.
- `direction` — Whether the signal is input, output, bidirectional, power, or ground.
- `mapping` — The structured relationship between two connected systems.

## 7. Beginner-Friendly Explanation

The pin map answers: "Which board pin goes to which device signal?"

The interface table answers: "What does that signal do?"

## 8. Engineering-Level Explanation

Pin and interface documentation transforms the wiring from a visual assembly into a reviewable engineering artifact.

This matters because debugging is much easier when each signal has a defined role.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

Use this mapping workflow:

```text
List signals → Identify board pins → Identify device-side names → Assign direction → Add purpose and notes → Verify against the actual wiring
```

## 10. Line-by-Line or Part-by-Part Explanation

`signal`  
The named electrical or protocol line such as SDA or SCL.

`board pin`  
The specific microcontroller connection used.

`device-side signal`  
The label used by the module.

`purpose`  
Why that signal exists in the system.

## 11. Guided Examples

### Example 1 — Pin Map Row

| Signal | Board Pin | Device Pin | Purpose |
|---|---|---|---|
| SDA | A4 | SDA | I2C data line |

### Example 2 — Interface Table Row

| Interface | Device | Direction | Notes |
|---|---|---|---|
| I2C | BME280 | Bidirectional data bus | Uses SDA and SCL with device address |

### Example 3 — Anti-Pattern: Diagram Only, No Mapping Table

Weak approach:

```text
Rely only on the wiring photo and expect the reviewer to guess signal meaning.
```

Stronger approach:

```text
Use both a photo or diagram and explicit tables so the signal roles are written down clearly.
```

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Explain what a pin map is.

#### B. Technical Exercise

List the power, ground, and main interface signals for your module.

#### C. Engineering Interpretation

Explain why naming the signals is more useful than only naming the parts.

#### D. Evidence to Save

Save the mapping notes in:

```text
docs/pin_map.md
```

### Level 2 — Intermediate

#### A. Concept Check

Explain what the interface table adds that the pin map does not.

#### B. Technical Exercise

Create the first draft of the interface table.

#### C. Engineering Interpretation

Explain how direction or notes help a reviewer understand the signals faster.

#### D. Evidence to Save

Save the table in:

```text
docs/interface_table.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain how a wrong pin map can create a false software debugging path.

#### B. Technical Exercise

Compare the table against the actual breadboard or diagram and correct one mismatch if found.

#### C. Engineering Interpretation

Explain how the corrected mapping reduces bring-up risk.

#### D. Evidence to Save

Save the corrected version in:

```text
docs/pin_map.md
docs/interface_table.md
```

### Level 4 — Expert

#### A. Concept Check

Explain why mapping artifacts are useful even after the system starts working.

#### B. Technical Exercise

Write a short reviewer note explaining the most important signal in the project.

#### C. Engineering Interpretation

Explain what would be hardest to troubleshoot if the map and interface table were missing.

#### D. Evidence to Save

Save the note in:

```text
weekly_report.md
```

## 13. Apply This Session to the Weekly Lab

Create the Week 03 pin map and interface table before deep implementation begins, then verify them against the real wiring.

## 14. Required Evidence

Save the mapping artifacts in:

- `docs/pin_map.md`
- `docs/interface_table.md`

## 15. Validation Checklist

- Does every major signal appear in the pin map?
- Does the interface table explain direction and notes?
- Does the mapping match the actual wiring?
- Can the intern explain the purpose of each major signal?

## 16. Common Mistakes

- Documenting the board pins but not the device-side pins.
- Leaving signal purpose or notes blank.
- Assuming the diagram alone is enough.

## 17. Consequences of Misuse or Misunderstanding

Weak signal documentation makes the project harder to reproduce and makes interface debugging slower because the reviewer cannot tell what each wire is supposed to do.

## 18. Mentor or Self-Review Questions

1. What is the difference between a pin map and an interface table?
2. Which signal is most critical in your project?
3. How does the table help during debugging?
4. What mismatch would be most dangerous to miss?

## 19. Reflection Prompt

What did the mapping documents reveal that was not obvious when you only looked at the breadboard?

## 20. Interview Explanation

> I created a pin map and interface table so the device integration could be reviewed as an engineered signal plan rather than only a physical breadboard layout.

## 21. Completion Criteria

This session is complete when the intern creates a usable pin map and interface table and verifies that both match the real setup.

## 22. Closing Mentor Note

If the signal plan is not documented, the project is harder to trust.

Mapping is not paperwork. It is part of interface engineering.