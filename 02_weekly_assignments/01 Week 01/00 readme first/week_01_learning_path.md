# Week 01 Learning Path — Electrical Foundations & First Embedded System

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 01  
**Main Lab:** LED Status Controller  
**Purpose:** Guide the intern through the correct order of learning, practice, application, validation, documentation, mentor review, and reflection.

---

## 1. How to Use This Learning Path

This learning path is the recommended sequence for completing Week 01. It is not only a schedule. It is a workflow for becoming more internship-ready.

The intern should not jump directly into wiring or code. The intern should first understand the professional expectation, create a repository structure, learn the concepts, practice them, apply them, validate them, document the evidence, and explain the work.

Every major concept follows this cycle:

```text
Learn → Observe → Practice → Apply → Validate → Document → Explain → Reflect
```

The goal is not speed. The goal is disciplined technical learning.

---

## 2. Weekly Learning Outcomes

By the end of Week 01, the intern should be able to:

1. Explain what internship-ready engineering work means.
2. Organize a GitHub repository for reviewable technical work.
3. Write readable Markdown documentation.
4. Identify and capture engineering evidence.
5. Explain voltage, current, resistance, and power using beginner-friendly and engineering language.
6. Use Ohm’s Law to calculate LED resistor values.
7. Build a complete breadboard circuit with LEDs and resistors.
8. Program Arduino digital outputs.
9. Modify timing values and observe physical behavior changes.
10. Measure voltage with a multimeter.
11. Troubleshoot a simple circuit using observations, hypotheses, tests, and evidence.
12. Present the project professionally in a mentor review or internship interview.

---

## 3. Phase-Based Weekly Flow

## Phase 1 — Orientation and Professional Setup

**Recommended time:** 1–2 hours  
**Primary files:** `README.md`, `sessions/01_engineering_mindset.md`, `sessions/02_github_repository_discipline.md`

### Goals

- Understand the Week 01 mission.
- Understand why evidence matters.
- Create the initial project repository.
- Create the folder structure before building.

### Required actions

1. Read `README.md`.
2. Read `sessions/01_engineering_mindset.md`.
3. Create the repository folder structure.
4. Create placeholder files for documentation, evidence, code, test logs, and reports.
5. Make the first meaningful Git commit.

If Git is new, use the Git command log template as an optional support file to create `docs/git_command_log.md` while learning the command sequence.

### Evidence to save

```text
evidence/github_repository_screenshot.png
docs/git_commit_history.md
docs/engineering_mindset_notes.md
```

### Pause and verify

Before moving forward, the intern should be able to explain:

- What does “internship-ready work” mean?
- What evidence will be required this week?
- Why is the repository created before the lab is complete?

---

## Phase 2 — Documentation and Evidence Discipline

**Recommended time:** 2–3 hours  
**Primary files:** `sessions/03_markdown_technical_documentation.md`, `sessions/04_engineering_evidence.md`

### Goals

- Learn how Markdown supports technical documentation.
- Understand what counts as evidence.
- Create an evidence index before collecting final evidence.

### Required actions

1. Create or update `README.md` in the intern repository.
2. Create `evidence/evidence_index.md`.
3. Create `test_logs/test_log.md`.
4. Create `test_logs/measurement_table.md`.
5. Create `docs/troubleshooting_notes.md`.

### Evidence to save

```text
README.md
evidence/evidence_index.md
test_logs/test_log.md
test_logs/measurement_table.md
docs/troubleshooting_notes.md
```

### Pause and verify

The intern should be able to answer:

- What is the difference between a claim and evidence?
- Why is “it worked” not enough?
- Where will each proof item be stored?

---

## Phase 3 — Electrical Foundations

**Recommended time:** 4–6 hours  
**Primary files:** Sessions 05–09

### Required sessions

1. `sessions/05_voltage.md`
2. `sessions/06_current.md`
3. `sessions/07_resistance.md`
4. `sessions/08_power.md`
5. `sessions/09_ohms_law_resistor_selection.md`

### Goals

- Learn basic electrical quantities.
- Practice unit conversions.
- Calculate current, resistance, and power.
- Select a safe resistor value for LEDs.

### Required practice pattern

For every quantitative concept, the intern must complete four levels of practice:

```text
Level 1 — Easy
Level 2 — Intermediate
Level 3 — Advanced
Level 4 — Expert
```

Each level must include:

```text
A. Concept Check
B. Technical Exercise or Calculation
C. Engineering Interpretation
D. Evidence to Save
```

### Required calculation format

Use this calculation structure:

```markdown
#### Given

#### Formula

#### Unit Conversion

#### Substitution

#### Calculation

#### Final Answer

#### Engineering Interpretation

#### Evidence to Save
```

### Evidence to save

```text
docs/concept_notes.md
docs/ohms_law_resistor_calculation.md
test_logs/measurement_table.md
```

### Pause and verify

The intern should be able to explain:

- What is voltage?
- What is current?
- What is resistance?
- Why does an LED need a resistor?
- How is resistor value calculated?
- What could happen if current is not limited?

---

## Phase 4 — Hardware Understanding and Circuit Preparation

**Recommended time:** 2–4 hours  
**Primary files:** Sessions 10–11

### Required sessions

1. `sessions/10_led_polarity_forward_voltage.md`
2. `sessions/11_breadboards_complete_circuit_paths.md`

### Goals

- Identify LED anode and cathode.
- Understand LED forward voltage.
- Understand breadboard internal connections.
- Trace the complete current path before applying power.

### Required actions

1. Identify resistor values.
2. Identify LED polarity.
3. Draw the intended circuit path.
4. Create a circuit diagram.
5. Verify the circuit path before powering.

### Evidence to save

```text
docs/component_notes.md
diagrams/circuit_diagram.png
evidence/breadboard_photo.jpg
```

### Pause and verify

The intern should be able to point to the circuit and explain:

```text
Arduino digital pin → resistor → LED anode → LED cathode → GND
```

The intern must explain why this is a complete path.

---

## Phase 5 — Arduino Digital Output and Code Structure

**Recommended time:** 3–5 hours  
**Primary files:** Sessions 12–14

### Required sessions

1. `sessions/12_arduino_uno_digital_output.md`
2. `sessions/13_arduino_code_structure.md`
3. `sessions/14_timing_observation_behavior_change.md`

### Goals

- Understand Arduino digital output.
- Write code with meaningful variable names.
- Use comments that explain intent.
- Modify timing values and observe behavior.
- Connect code changes to physical output changes.

### Required actions

1. Write one-LED blink code.
2. Modify the blink interval.
3. Add LED 2 with a different timing behavior.
4. Add meaningful comments.
5. Record timing observations.

### Evidence to save

```text
code/led_status_controller/led_status_controller.ino
test_logs/timing_observations.md
test_logs/test_log.md
```

### Pause and verify

The intern should be able to answer:

- What does `pinMode()` do?
- What does `digitalWrite()` do?
- What does HIGH mean physically?
- Why are named constants better than unexplained numbers?
- What changed when the timing values changed?

---

## Phase 6 — Measurement and Validation

**Recommended time:** 2–4 hours  
**Primary files:** `sessions/15_multimeter_measurement.md`, templates, test logs

### Goals

- Use a multimeter safely and correctly.
- Measure DC voltage relative to GND.
- Measure output pin HIGH and LOW values.
- Measure voltage drops across LED and resistor.
- Record results as evidence.

### Required measurements

Record at least five measurements:

| Measurement | Expected Approximate Value |
|---|---:|
| Arduino 5V to GND | ~5.0V |
| Pin 8 HIGH to GND | ~5.0V |
| Pin 8 LOW to GND | ~0.0V |
| LED voltage drop | Depends on color |
| Resistor voltage drop | Remaining voltage |

Additional recommended measurements:

| Measurement | Expected Approximate Value |
|---|---:|
| Pin 9 HIGH to GND | ~5.0V |
| Pin 9 LOW to GND | ~0.0V |
| LED 2 voltage drop | Depends on color |
| LED 2 resistor voltage drop | Remaining voltage |

### Evidence to save

```text
test_logs/measurement_table.md
evidence/multimeter_measurement_photo.jpg
```

### Pause and verify

The intern should be able to explain:

- Why voltage is measured between two points.
- Why GND is used as a reference.
- What HIGH and LOW measured values prove.
- Why LED and resistor voltage drops should relate to the supply voltage.

---

## Phase 7 — Troubleshooting and Controlled Fault Learning

**Recommended time:** 1–3 hours  
**Primary file:** `sessions/16_troubleshooting_like_an_engineer.md`

### Goals

- Learn that troubleshooting is not failure.
- Practice structured investigation.
- Create at least one troubleshooting record.

### Required troubleshooting structure

```text
Problem → Observation → Hypothesis → Test → Result → Fix → Lesson Learned
```

### Recommended controlled faults

Choose one controlled learning fault:

1. Reverse one LED.
2. Disconnect GND.
3. Move a resistor out of series.
4. Use the wrong Arduino pin in code.
5. Forget to set a pin as OUTPUT.

### Evidence to save

```text
docs/troubleshooting_notes.md
evidence/evidence_index.md
```

### Pause and verify

The intern should be able to explain:

- What problem happened?
- What was observed?
- What hypothesis was tested?
- What evidence confirmed or rejected the hypothesis?
- What fix was applied?
- What lesson was learned?

---

## Phase 8 — Weekly Report, Mentor Review, and Interview Explanation

**Recommended time:** 2–4 hours  
**Primary files:** `weekly_report.md`, `week_01_assignment.md`, rubric

### Goals

- Summarize the week professionally.
- Connect concepts to evidence.
- Prepare for mentor or self-review.
- Convert technical work into interview language.

### Required actions

1. Complete `weekly_report.md`.
2. Update all evidence paths.
3. Review test cases.
4. Review measurement table.
5. Review troubleshooting notes.
6. Review GitHub commit history.
7. Practice the mentor review questions.
8. Write the final interview explanation.

### Evidence to save

```text
weekly_report.md
docs/git_commit_history.md
evidence/evidence_index.md
```

---

## 4. Daily Suggested Schedule

| Day | Focus | Main Output |
|---:|---|---|
| Day 1 | Orientation, engineering mindset, GitHub setup | Repository structure and first commit |
| Day 2 | Markdown, evidence, voltage, current | Concept notes and evidence index |
| Day 3 | Resistance, power, Ohm’s Law | Resistor calculation notes |
| Day 4 | LED polarity, breadboard paths, initial circuit | Circuit diagram and breadboard draft |
| Day 5 | Arduino digital output and timing behavior | Working LED code and timing observations |
| Day 6 | Measurement and troubleshooting | Measurement table and troubleshooting record |
| Day 7 | Weekly report and mentor review | Final report and interview explanation |

---

## 5. Weekly Review Gates

### Gate 1 — Repository Ready

The repository exists, has clear folders, and includes placeholder documentation files.

### Gate 2 — Concept Practice Complete

The intern completed concept notes, calculations, and required session exercises.

### Gate 3 — Lab Build Working

The LED Status Controller works with two LEDs and individual resistors.

### Gate 4 — Evidence Captured

Photos, diagrams, test logs, measurements, troubleshooting notes, and commit history exist.

### Gate 5 — Explanation Ready

The intern can explain the design, calculations, measurements, test results, troubleshooting, and lessons learned.

---

## 6. Final Week 01 Interview Explanation

The intern should prepare this explanation and then customize it with real values:

> “During Week 01 of ORION Engineering Labs, I built a microcontroller-based LED status controller using an Arduino, two LEDs, and current-limiting resistors. I calculated resistor values using Ohm’s Law, wired the circuit on a breadboard, programmed digital outputs, modified timing behavior, measured voltage with a multimeter, documented troubleshooting, and organized the complete evidence package in GitHub.”

A stronger version should include real values:

> “For my Week 01 LED Status Controller, I used Arduino pins 8 and 9, selected 330 ohm resistors based on a 5V output, an estimated LED forward voltage, and a target current near 10mA. I measured the 5V rail, HIGH and LOW output states, LED voltage drop, and resistor voltage drop. My repository includes the source code, circuit diagram, breadboard photo, measurement table, test log, troubleshooting notes, and weekly report.”

---

## 7. Closing Mentor Note

Do not treat this week as a simple LED project. Treat it as the first professional proof that you can learn carefully, build safely, measure honestly, document clearly, and explain your work with confidence.
