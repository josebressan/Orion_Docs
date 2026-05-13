# Week 01 Assignment — Electrical Foundations & First Embedded System

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 01  
**Assignment:** Build, validate, document, and explain an LED Status Controller  
**Main Lab:** LED Status Controller  
**Required Output:** A complete, reviewable GitHub repository with code, diagrams, measurements, tests, evidence, troubleshooting notes, and a weekly report

---

## 1. Assignment Purpose

This assignment teaches the intern how to complete a small technical project using professional engineering habits.

The goal is not only to make LEDs blink. The goal is to practice the complete engineering workflow:

```text
Understand → Build → Test → Measure → Troubleshoot → Document → Explain
```

A blinking LED without evidence is a tutorial result. A blinking LED with calculations, measurements, diagrams, tests, troubleshooting, and documentation is engineering practice.

---

## 2. Career-Relevance Purpose

In a real internship, a mentor may not care only that something worked. They will care whether the intern can:

- Follow requirements.
- Work safely.
- Understand the components.
- Make reasonable calculations.
- Validate with measurements.
- Capture evidence.
- Communicate clearly.
- Troubleshoot without random guessing.
- Organize work so others can review it.

This assignment gives the intern practice in those expectations using a small embedded system.

---

## 3. Learning Objectives

By completing this assignment, the intern will be able to:

1. Explain the purpose of voltage, current, resistance, and power in a simple LED circuit.
2. Use Ohm’s Law to select a resistor for an LED.
3. Explain why current limiting matters.
4. Identify LED polarity.
5. Trace a complete circuit path on a breadboard.
6. Configure Arduino digital pins as outputs.
7. Write and modify Arduino blink code.
8. Measure voltage with a multimeter.
9. Record structured test cases.
10. Document at least one troubleshooting process.
11. Organize a professional GitHub repository.
12. Prepare a mentor-ready and interview-ready explanation.

---

## 4. Required Materials and Tools

| Material or Tool | Required? | Purpose |
|---|---:|---|
| Arduino Uno or compatible board | Yes | Microcontroller used to control LEDs. |
| USB cable | Yes | Powers and programs the Arduino. |
| Breadboard | Yes | Builds a temporary circuit without soldering. |
| Jumper wires | Yes | Connects Arduino, breadboard, resistors, and LEDs. |
| LEDs, at least two colors preferred | Yes | Visual outputs for status behavior. |
| 220 ohm or 330 ohm resistors | Yes | Limits LED current. |
| Multimeter | Yes | Measures DC voltage and validates circuit behavior. |
| Arduino IDE or PlatformIO | Yes | Writes, compiles, and uploads Arduino code. |
| VS Code | Recommended | Edits code and Markdown documentation. |
| Git | Yes | Tracks local changes. |
| GitHub | Yes | Hosts the reviewable project repository. |
| Draw.io, Excalidraw, Tinkercad Circuits, or Fritzing | Recommended | Creates the circuit diagram. |
| Push button | Optional | Stretch challenge input component. |

---

## 5. Required Concepts

The intern must complete or review these concepts before final submission:

1. Engineering mindset.
2. GitHub repository discipline.
3. Markdown technical documentation.
4. Engineering evidence.
5. Voltage.
6. Current.
7. Resistance.
8. Power.
9. Ohm’s Law.
10. LED polarity and forward voltage.
11. Breadboard paths.
12. Arduino digital output.
13. Arduino code structure.
14. Timing behavior.
15. Multimeter measurement.
16. Troubleshooting.

---

## 6. Main Project: LED Status Controller

Build a microcontroller-based LED Status Controller.

The system must use an Arduino or compatible microcontroller to control at least two LEDs.

### Functional requirements

| Requirement ID | Requirement |
|---|---|
| R-01 | The system must control at least two LEDs. |
| R-02 | LED 1 must blink at a fixed interval. |
| R-03 | LED 2 must blink with a different interval or behavior. |
| R-04 | Each LED must use its own resistor. |
| R-05 | The source code must use meaningful variable names. |
| R-06 | The source code must include useful comments. |
| R-07 | Timing values must be modified and observed. |
| R-08 | At least five voltage measurements must be recorded. |
| R-09 | A circuit diagram must show pins, resistors, LEDs, and GND. |
| R-10 | A breadboard photo must show the physical build. |
| R-11 | At least one troubleshooting record must be documented. |
| R-12 | The GitHub repository must contain code, diagrams, evidence, test logs, docs, and a weekly report. |

---

## 7. Required Folder Structure

Create this structure in GitHub:

```text
orion-engineering-labs/
└── week_01_electrical_foundations/
    ├── README.md
    ├── code/
    │   └── led_status_controller/
    │       └── led_status_controller.ino
    ├── diagrams/
    │   └── circuit_diagram.png
    ├── docs/
    │   ├── concept_notes.md
    │   ├── engineering_mindset_notes.md
    │   ├── ohms_law_resistor_calculation.md
    │   ├── component_notes.md
    │   ├── troubleshooting_notes.md
    │   └── git_commit_history.md
    ├── evidence/
    │   ├── evidence_index.md
    │   ├── breadboard_photo.jpg
    │   ├── multimeter_measurement_photo.jpg
    │   └── github_repository_screenshot.png
    ├── test_logs/
    │   ├── test_log.md
    │   ├── measurement_table.md
    │   └── timing_observations.md
    └── weekly_report.md
```

Optional Git onboarding support file:

```text
docs/git_command_log.md
```

Use the Git command log only when Git is new, when setup problems occur, or when a mentor asks for command-by-command proof of the repository setup process.

---

## 8. Step-by-Step Assignment Procedure

## Step 1 — Prepare the repository

Create the folder structure before building the circuit.

### Why this matters

Professional work is easier to review when the evidence locations are known before the work begins.

### Evidence to save

```text
evidence/github_repository_screenshot.png
docs/git_commit_history.md
```

If Git is new, use the Git command log template to create `docs/git_command_log.md` as optional support documentation.

---

## Step 2 — Write the starting README

Include:

1. Project title.
2. Week objective.
3. Hardware list.
4. Software list.
5. Pin assignment table.
6. Evidence plan.
7. How to run the project.
8. Completion status.

### Evidence to save

```text
README.md
```

---

## Step 3 — Study the components

Before wiring, identify:

- LED anode.
- LED cathode.
- Resistor value.
- Arduino GND.
- Arduino digital pins.
- Breadboard row connections.

### Evidence to save

```text
docs/component_notes.md
```

---

## Step 4 — Calculate resistor value

Use this formula:

```text
R = (Vsupply - Vled) / Iled
```

### Required calculation format

```markdown
#### Given

Vsupply = 5V
Vled = [estimated LED forward voltage]
Iled = [target current in A]

#### Formula

R = (Vsupply - Vled) / Iled

#### Unit Conversion

10mA = 0.010A

#### Substitution

R = (5V - 2V) / 0.010A

#### Calculation

R = 3V / 0.010A
R = 300Ω

#### Final Answer

Nearest common resistor value: 330Ω

#### Engineering Interpretation

A 330Ω resistor limits LED current to a safer range for the LED and Arduino pin.
```

### Evidence to save

```text
docs/ohms_law_resistor_calculation.md
```

---

## Step 5 — Build LED 1 circuit

Recommended path:

```text
Arduino pin 8 → resistor → LED anode → LED cathode → GND
```

### Validation

Before powering, trace the path with your finger.

### Evidence to save

```text
evidence/breadboard_photo.jpg
```

---

## Step 6 — Program LED 1

Write code that blinks LED 1 at 1000 ms ON and 1000 ms OFF.

### Minimum code expectations

- Header comment.
- Meaningful variable name.
- `pinMode()` used correctly.
- `digitalWrite()` used correctly.
- Timing value explained.

### Evidence to save

```text
code/led_status_controller/led_status_controller.ino
```

---

## Step 7 — Modify LED 1 timing

Test at least three timing patterns:

| Timing Pattern | Expected Behavior |
|---|---|
| 1000 ms ON / 1000 ms OFF | Slow steady blink |
| 500 ms ON / 500 ms OFF | Faster blink |
| 200 ms ON / 800 ms OFF | Short flash with longer pause |

### Evidence to save

```text
test_logs/timing_observations.md
```

---

## Step 8 — Add LED 2

Recommended path:

```text
Arduino pin 9 → resistor → LED 2 anode → LED 2 cathode → GND
```

LED 2 must blink differently from LED 1.

### Evidence to save

```text
code/led_status_controller/led_status_controller.ino
evidence/breadboard_photo.jpg
```

---

## Step 9 — Measure voltages

Use a multimeter in DC voltage mode.

Required measurements:

1. Arduino 5V to GND.
2. Pin 8 HIGH to GND.
3. Pin 8 LOW to GND.
4. LED 1 voltage drop.
5. Resistor 1 voltage drop.

Recommended additional measurements:

6. Pin 9 HIGH to GND.
7. Pin 9 LOW to GND.
8. LED 2 voltage drop.
9. Resistor 2 voltage drop.

### Evidence to save

```text
test_logs/measurement_table.md
evidence/multimeter_measurement_photo.jpg
```

---

## Step 10 — Create circuit diagram

The diagram must include:

- Arduino pins.
- LED labels.
- Resistor values.
- GND.
- Direction of the intended current path.

### Evidence to save

```text
diagrams/circuit_diagram.png
```

---

## Step 11 — Complete structured test cases

Use the table in the required test case section.

### Evidence to save

```text
test_logs/test_log.md
```

---

## Step 12 — Document troubleshooting

At least one troubleshooting entry is required.

If nothing failed naturally, create a controlled learning fault such as reversing an LED or disconnecting GND.

Use this structure:

```text
Problem → Observation → Hypothesis → Test → Result → Fix → Lesson Learned
```

### Evidence to save

```text
docs/troubleshooting_notes.md
```

---

## Step 13 — Commit and push

Minimum meaningful commits:

```text
Commit 1: Create Week 01 repository structure
Commit 2: Add concept notes and resistor calculation
Commit 3: Add LED status controller code
Commit 4: Add circuit diagram and build evidence
Commit 5: Add measurements, tests, troubleshooting, and weekly report
```

### Evidence to save

```text
docs/git_commit_history.md
```

---

## 9. Required Test Cases

Create `test_logs/test_log.md`.

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Code uploads successfully | Upload completes without error | | | | |
| TC-02 | LED 1 blinks at 1 second interval | LED 1 turns ON/OFF every 1 second | | | | |
| TC-03 | LED 1 timing changes correctly | Behavior changes visibly when timing changes | | | | |
| TC-04 | LED 2 follows assigned behavior | LED 2 blinks differently from LED 1 | | | | |
| TC-05 | Pin 8 HIGH voltage measured | Pin reads near 5V relative to GND | | | | |
| TC-06 | Pin 8 LOW voltage measured | Pin reads near 0V relative to GND | | | | |
| TC-07 | Circuit diagram matches breadboard wiring | Diagram and photo align | | | | |
| TC-08 | Each LED has its own resistor | Each LED has current limiting | | | | |
| TC-09 | Troubleshooting item documented | Troubleshooting record is complete | | | | |
| TC-10 | Repository is reviewable | Reviewer can find code, evidence, measurements, tests, and report | | | | |

---

## 10. Required Measurement Table

Create `test_logs/measurement_table.md`.

```markdown
# Week 01 Measurement Table

| Measurement | Expected Approximate Value | Actual Value | Pass/Fail | Notes |
|---|---:|---:|---|---|
| Arduino 5V to GND | ~5.0V | | | |
| Pin 8 HIGH to GND | ~5.0V | | | |
| Pin 8 LOW to GND | ~0.0V | | | |
| Pin 9 HIGH to GND | ~5.0V | | | |
| Pin 9 LOW to GND | ~0.0V | | | |
| LED 1 voltage drop | Depends on color | | | |
| LED 1 resistor voltage drop | Remaining voltage | | | |
| LED 2 voltage drop | Depends on color | | | |
| LED 2 resistor voltage drop | Remaining voltage | | | |
```

---

## 11. Required Deliverables

Week 01 is complete only when the repository includes:

1. `README.md`.
2. Arduino source code.
3. Circuit diagram.
4. Breadboard photo.
5. Multimeter measurement table.
6. Multimeter evidence photo.
7. Test log.
8. Troubleshooting notes.
9. Concept notes.
10. Ohm’s Law resistor calculation.
11. Component notes.
12. Evidence index.
13. Git commit history.
14. Weekly report.
15. Optional Git command log when a mentor wants detailed Git process evidence.
16. Optional demo video link.

---

## 12. Weekly Report Structure

Create `weekly_report.md`.

```markdown
# Week 01 Weekly Report — Electrical Foundations & First Embedded System

## 1. Summary

## 2. Technical Concepts Practiced

## 3. Requirements

## 4. Design Description

## 5. Hardware and Software Used

## 6. Circuit Explanation

## 7. Code Explanation

## 8. Resistor Calculation

## 9. Build Evidence

## 10. Measurement Results

## 11. Test Results

## 12. Troubleshooting

## 13. Known Issues or Limitations

## 14. Lessons Learned

## 15. Career Connection

## 16. Next Week Preparation
```

---

## 13. Mentor Review Questions

The mentor or self-review should ask:

1. What did you build?
2. Why does each LED need a resistor?
3. How did you calculate resistor value?
4. What is voltage?
5. What is current?
6. What is resistance?
7. What is power?
8. What does GND mean in your circuit?
9. What does HIGH mean on your Arduino output?
10. What did you measure with the multimeter?
11. What evidence proves the circuit worked?
12. What was your troubleshooting issue?
13. What would happen without a resistor?
14. How does your GitHub repository prove your work?
15. How would you explain this lab in an internship interview?

---

## 14. Reflection Prompt

Write 150–250 words using this structure:

```text
Before this week, I thought...
Now I understand...
One calculation, measurement, or test I completed was...
One mistake, confusion, or challenge was...
The evidence that improved my confidence was...
This matters professionally because...
```

Avoid generic statements such as:

```text
I learned a lot.
It was interesting.
The lab was good.
```

Use specific technical details.

---

## 15. Stretch Challenges

Choose one only after the core requirements are complete:

1. Add a push button that changes LED behavior.
2. Rewrite blink logic using `millis()` instead of `delay()`.
3. Create a three-LED traffic light simulation.
4. Add a startup pattern that flashes both LEDs three times.
5. Create a troubleshooting comparison table for at least three faults.

Stretch work must not replace required evidence.

---

## 16. Interview Talking Point

Basic version:

> “I built an Arduino LED Status Controller with two LEDs and current-limiting resistors. I documented the circuit, code, measurements, tests, and troubleshooting in GitHub.”

Stronger version:

> “I built a two-LED Arduino status controller using separate current-limiting resistors. I calculated resistor values using Ohm’s Law, programmed different timing behaviors, measured output HIGH and LOW voltages with a multimeter, documented voltage drops across the LED and resistor, created a circuit diagram, captured breadboard evidence, logged test cases, and wrote troubleshooting notes so the work could be reviewed and reproduced.”

---

## 17. Completion Criteria

The assignment is complete when:

- All functional requirements are satisfied.
- All required files exist.
- The resistor calculation is correct and documented.
- The circuit diagram and breadboard photo match.
- The code is readable and commented.
- The measurement table includes actual values.
- The test log includes pass/fail results.
- Troubleshooting is documented honestly.
- The evidence index maps proof to requirements.
- The weekly report is complete.
- The intern can explain the project professionally.

---

## 18. Definition of Done

The final submission must be reviewable without verbal explanation.

A reviewer should be able to open the repository and understand:

```text
What was built.
Why it was built.
How it was wired.
How it was coded.
How resistor values were selected.
What was measured.
What was tested.
What failed or was troubleshot.
What evidence proves the work.
What the intern learned.
```

If the reviewer needs to ask where the code, evidence, tests, measurements, or report are located, the assignment is not done.

---

## 19. Closing Mentor Note

Do not hide confusion. Use confusion as evidence of where learning must happen.

A strong intern is not the one who never gets stuck. A strong intern is the one who investigates, documents, learns, and improves.
