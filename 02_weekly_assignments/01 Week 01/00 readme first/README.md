# Week 01 — Electrical Foundations & First Embedded System

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 01  
**Theme:** Electrical foundations, engineering setup, documentation discipline, and first embedded system  
**Main Lab:** LED Status Controller  
**Audience:** Engineering interns preparing for electrical engineering, computer engineering, robotics, mechatronics, embedded systems, or related technical internships  
**Delivery Standard:** Mentor-led, beginner-friendly, evidence-driven, professionally demanding, and internship-ready

---

## 1. Week Mission

This week introduces the intern to the habits required to perform technical work like an engineer, not only like someone following a tutorial.

The intern will build a simple LED Status Controller using a microcontroller, LEDs, resistors, a breadboard, code, measurements, test logs, troubleshooting notes, and GitHub documentation.

The visible result is simple: LEDs blink.

The professional result is deeper: the intern learns how to understand, build, measure, validate, document, troubleshoot, and explain a small physical system with evidence.

By the end of this week, the intern should be able to say:

> “I built a microcontroller-based LED status controller, calculated safe resistor values using Ohm’s Law, wired the circuit on a breadboard, programmed digital outputs, measured voltages with a multimeter, documented evidence in GitHub, tested behavior changes, recorded troubleshooting, and prepared a clear explanation for a mentor or internship interviewer.”

---

## 2. Why This Week Matters Professionally

Many interns know formulas, commands, or code examples, but still struggle to prove that their work is correct. Real engineering teams expect more than completion. They expect evidence, communication, reproducibility, safety, and ownership.

This week teaches the intern to answer professional questions such as:

- What did you build?
- Why did you build it that way?
- What assumptions did you make?
- What did you calculate?
- What did you measure?
- What evidence proves the result?
- What failed or confused you?
- How did you troubleshoot it?
- Can another person reproduce your work from your repository?

This is the difference between a school-style lab and internship-ready engineering work.

---

## 3. Required Week Structure

The Week 01 work package is organized as a modular Markdown delivery.

```text
week_01_electrical_foundations/
├── README.md
├── week_01_learning_path.md
├── week_01_assignment.md
├── sessions/
│   ├── 01_engineering_mindset.md
│   ├── 02_github_repository_discipline.md
│   ├── 03_markdown_technical_documentation.md
│   ├── 04_engineering_evidence.md
│   ├── 05_voltage.md
│   ├── 06_current.md
│   ├── 07_resistance.md
│   ├── 08_power.md
│   ├── 09_ohms_law_resistor_selection.md
│   ├── 10_led_polarity_forward_voltage.md
│   ├── 11_breadboards_complete_circuit_paths.md
│   ├── 12_arduino_uno_digital_output.md
│   ├── 13_arduino_code_structure.md
│   ├── 14_timing_observation_behavior_change.md
│   ├── 15_multimeter_measurement.md
│   └── 16_troubleshooting_like_an_engineer.md
├── labs/
│   └── lab_01_led_status_controller.md
├── templates/
│   ├── git_command_log_template.md
│   ├── git_commit_history_template.md
│   ├── weekly_report_template.md
│   ├── test_log_template.md
│   ├── troubleshooting_log_template.md
│   ├── evidence_index_template.md
│   └── measurement_table_template.md
├── rubrics/
│   └── week_01_rubric.md
├── references/
│   └── week_01_references.md
```

This README is the map. The deep learning happens in the session files. The hands-on build happens in the lab file. The templates define repeatable documentation. The rubric defines the quality standard.

---

## 4. Required Sessions

Complete the sessions in order.

| Session | Title | Primary Outcome |
|---:|---|---|
| 01 | Engineering Mindset | Think with evidence, assumptions, tests, and accountability. |
| 02 | GitHub Repository Discipline | Organize work so another person can review it. |
| 03 | Markdown Technical Documentation | Write clear technical documentation in Markdown. |
| 04 | Engineering Evidence | Prove work using artifacts, logs, diagrams, measurements, and screenshots. |
| 05 | Voltage | Understand and measure electrical potential difference. |
| 06 | Current | Understand charge flow and why current limiting matters. |
| 07 | Resistance | Understand how resistors control current. |
| 08 | Power | Calculate basic electrical power and understand component limits. |
| 09 | Ohm’s Law and Resistor Selection | Calculate safe resistor values for LEDs. |
| 10 | LED Polarity and Forward Voltage | Wire LEDs correctly and understand diode behavior. |
| 11 | Breadboards and Complete Circuit Paths | Trace actual electrical paths on a breadboard. |
| 12 | Arduino Uno and Digital Output | Use digital pins to control physical outputs. |
| 13 | Arduino Code Structure | Understand setup, loop, variables, comments, and maintainability. |
| 14 | Timing, Observation, and Behavior Change | Connect software timing changes to physical behavior. |
| 15 | Multimeter Measurement | Use measurements as engineering evidence. |
| 16 | Troubleshooting Like an Engineer | Investigate failures using a structured process. |

---

## 5. Required Lab

The required lab is:

```text
labs/lab_01_led_status_controller.md
```

The intern must build a two-LED status controller that satisfies the following:

1. Controls at least two LEDs.
2. Blinks LED 1 at a fixed interval.
3. Blinks LED 2 at a different interval or behavior.
4. Uses one resistor per LED.
5. Uses meaningful variable names and comments.
6. Includes a circuit diagram.
7. Includes a breadboard photo.
8. Includes multimeter measurements.
9. Includes structured test cases.
10. Includes at least one troubleshooting record.
11. Includes GitHub commit history.
12. Includes a weekly report.

---

## 6. Required Evidence

Every claim must be supported by evidence.

Required evidence files:

```text
evidence/evidence_index.md
evidence/breadboard_photo.jpg
evidence/multimeter_measurement_photo.jpg
evidence/github_repository_screenshot.png
diagrams/circuit_diagram.png
test_logs/test_log.md
test_logs/measurement_table.md
test_logs/timing_observations.md
docs/concept_notes.md
docs/engineering_mindset_notes.md
docs/ohms_law_resistor_calculation.md
docs/component_notes.md
docs/troubleshooting_notes.md
docs/git_commit_history.md
weekly_report.md
```

These are the core required evidence files for Week 01.

Recommended supporting evidence:

```text
docs/git_command_log.md
additional Git screenshots requested by a mentor
additional measurement rows beyond the five required baseline measurements
```

Use the recommended items when Git is new, when setup issues occur, or when a mentor wants more process visibility.

Use this evidence index format:

```markdown
| Evidence ID | File | Evidence Type | What It Proves | Related Requirement |
|---|---|---|---|---|
```

---

## 7. Required Repository Structure for Intern Work

The intern must create this working repository structure:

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

---

## 8. Recommended Sequence

1. Read this README.
2. Follow `week_01_learning_path.md`.
3. Complete each session in order.
4. Create the repository structure.
5. Complete the lab.
6. Record measurements and tests.
7. Complete troubleshooting documentation.
8. Update evidence index.
9. Complete weekly report.
10. Perform mentor or self-review.
11. Prepare the interview explanation.

---

## 9. Estimated Time Commitment

Recommended time for Week 01:

| Phase | Estimated Time |
|---|---:|
| Orientation and repository setup | 1–2 hours |
| Core concept sessions | 5–8 hours |
| Guided exercises and calculations | 3–5 hours |
| Lab build and code | 3–5 hours |
| Measurement, testing, and troubleshooting | 2–4 hours |
| Documentation and GitHub cleanup | 2–4 hours |
| Mentor review and reflection | 1–2 hours |

Total recommended time: **20–35 hours**.

Interns who are new to Git, breadboards, or multimeter work may need the upper end of that range.

---

## 10. Completion Criteria

Week 01 is complete only when:

- The LED Status Controller works.
- Each LED has its own resistor.
- The resistor calculation is documented.
- At least five voltage measurements are recorded.
- Test cases include expected result, actual result, pass/fail, and evidence.
- At least one troubleshooting record is complete.
- The circuit diagram matches the breadboard photo.
- The repository has meaningful commits.
- The weekly report is complete.
- The intern can explain the work without reading a script.

---

## 11. Definition of Done

The Week 01 submission is internship-ready when another person can open the repository and answer:

1. What was built?
2. Why was it built?
3. What concepts were practiced?
4. What calculations were completed?
5. What measurements were taken?
6. What tests were performed?
7. What evidence proves the work?
8. What issue was troubleshot?
9. What did the intern learn?
10. How would the intern explain this in an interview?

If the reviewer cannot answer these questions from the repository, the submission is not complete.

---

## 12. Closing Mentor Note

This week is not about pretending the work is difficult because the circuit is complex. The circuit is intentionally simple. The professional standard is what makes it serious.

Small systems reveal big habits.

An intern who can document a simple LED system with clarity, measurements, evidence, troubleshooting, and professional explanation is building the foundation for larger engineering work.
