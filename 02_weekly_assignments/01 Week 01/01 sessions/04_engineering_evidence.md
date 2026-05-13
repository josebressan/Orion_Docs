# Session 04 — Engineering Evidence

> ORION rule: do not treat this as a definition-only topic. Learn it, practice it, apply it, validate it, document it, and explain it like an intern.

---

## 1. Session Mission

In this session, you will learn how to prove engineering work.

A beginner may say:

> “It worked.”

An intern must learn to say:

> “Here is what I built, here is how I tested it, here is what I measured, here is what failed, here is what changed, and here is the evidence that supports my conclusion.”

Engineering evidence is one of the biggest differences between casual project work and professional technical work.

This session teaches you how to capture, organize, explain, and defend evidence for the Week 01 LED Status Controller.

By the end of this session, your repository should not simply contain files. It should contain proof.

---

## 2. What This Concept Means

Engineering evidence is proof that technical work was:

1. Built.
2. Tested.
3. Measured.
4. Observed.
5. Documented.
6. Reviewed.
7. Explained.

Evidence answers the question:

> “How do we know?”

If you say the LED blinked, evidence shows how you know.

If you say the resistor protected the LED, evidence shows the calculation, component value, circuit diagram, and measured behavior.

If you say the code worked, evidence shows the source code, upload result, test log, and observed behavior.

If you say you fixed a wiring mistake, evidence shows the problem, hypothesis, test, correction, and lesson learned.

Engineering evidence is not decoration. It is the technical proof behind your claim.

---

## 3. Why Engineering Evidence Matters

In real engineering work, unsupported claims are weak.

A professional does not only say:

> “The system worked.”

A professional shows:

- The design.
- The code.
- The test cases.
- The measurements.
- The photos.
- The diagrams.
- The failure notes.
- The fix.
- The final validation.

Engineering teams depend on evidence because people make decisions based on technical proof.

Evidence helps answer questions such as:

- Did the system actually work?
- Did it work once or repeatedly?
- Was it wired safely?
- Were the correct values used?
- Was the test valid?
- Was the measurement taken correctly?
- Was the failure understood?
- Can another person reproduce the result?
- Can a mentor trust the work?

Without evidence, the work becomes a story someone has to believe.

With evidence, the work becomes a technical record someone can review.

---

## 4. Professional Context

In professional engineering environments, evidence appears everywhere.

Examples:

| Professional Area | Evidence Used |
|---|---|
| Electrical engineering | Schematics, measurements, simulations, test reports |
| Embedded systems | Source code, firmware logs, oscilloscope captures, test cases |
| Robotics | Sensor logs, wiring diagrams, motion tests, calibration records |
| Manufacturing | Inspection reports, tolerances, quality checks |
| Software engineering | Commit history, unit tests, pull requests, bug reports |
| Safety systems | Risk assessments, validation records, compliance evidence |
| Field service | Photos, measurements, repair logs, root cause notes |

An intern who learns evidence discipline early becomes easier to trust.

A mentor does not want to chase missing files, guess what was tested, or ask repeatedly:

> “Where is the proof?”

A strong intern makes review easier.

That is professional maturity.

---

## 5. A Mentor-Level Way to Think About Evidence

Evidence should do four things:

```text
Show what was planned.
Show what was built.
Show what was tested.
Show what was learned.
```

In Week 01:

| Question | Evidence That Answers It |
|---|---|
| What was planned? | README, requirements, circuit diagram |
| What was built? | Breadboard photo, source code |
| What was tested? | Test log, measurement table |
| What was measured? | Multimeter readings, measurement photo |
| What failed? | Troubleshooting notes |
| What changed? | Git commit history |
| What was learned? | Weekly report, reflection |

If the evidence does not answer a question, the repository has a gap.

---

## 6. The Difference Between Evidence and Decoration

Not every file is useful evidence.

A blurry photo is not strong evidence.

A screenshot without explanation is not strong evidence.

A code file with no comments may be incomplete evidence.

A test log with empty actual results is not evidence.

A photo named `image1.jpg` is weak evidence because the reviewer does not know what it proves.

Evidence must be clear, intentional, named, and connected to the claim.

### Weak evidence

```text
image1.jpg
final.png
test.md
LED worked.
```

### Strong evidence

```text
evidence/breadboard_led_status_controller.jpg
evidence/multimeter_pin8_high_voltage.jpg
diagrams/week_01_led_status_controller_circuit.png
test_logs/week_01_test_log.md
docs/troubleshooting_reversed_led.md
```

Strong evidence tells the reviewer what the file is before they even open it.

---

## 7. Types of Evidence Required in Week 01

Week 01 requires multiple types of evidence because no single artifact proves everything.

| Evidence Type | Required File | What It Proves |
|---|---|---|
| Source code | `code/led_status_controller/led_status_controller.ino` | Shows the program used to control LEDs |
| Circuit diagram | `diagrams/circuit_diagram.png` | Shows intended wiring design |
| Breadboard photo | `evidence/breadboard_photo.jpg` | Shows physical circuit implementation |
| Measurement table | `test_logs/measurement_table.md` | Shows voltage values recorded during testing |
| Multimeter photo | `evidence/multimeter_measurement_photo.jpg` | Supports at least one measurement claim |
| Test log | `test_logs/test_log.md` | Shows expected vs actual behavior |
| Troubleshooting notes | `docs/troubleshooting_notes.md` | Shows how the intern investigated problems |
| Evidence index | `evidence/evidence_index.md` | Connects files to what they prove |
| Commit history | `docs/git_commit_history.md` | Shows how work evolved over time |
| Weekly report | `weekly_report.md` | Explains the completed work and lessons learned |

A professional submission should not make the mentor hunt for proof.

---

## 8. The Evidence Chain

Evidence should connect together like a chain.

```text
Requirement → Design → Build → Code → Test → Measurement → Evidence → Explanation
```

Example for LED 1:

| Evidence Chain Step | Week 01 Example |
|---|---|
| Requirement | LED 1 must blink at a fixed interval |
| Design | Circuit diagram shows LED 1 connected to pin 8 |
| Build | Breadboard photo shows LED 1 wiring |
| Code | Arduino code defines `statusLedPin = 8` |
| Test | Test log confirms LED 1 blinked |
| Measurement | Pin 8 HIGH/LOW voltage recorded |
| Evidence | Photo and measurement table saved |
| Explanation | Weekly report explains result |

If one link is missing, the reviewer may not fully trust the claim.

---

## 9. Weak vs Strong Evidence Statements

### Weak statement

> “LED worked.”

Why this is weak:

- Which LED?
- Which pin?
- What timing?
- What resistor?
- What test?
- What measurement?
- What evidence file?

### Better statement

> “LED 1 blinked.”

Better, but still incomplete.

### Strong statement

> “LED 1 was connected to Arduino pin 8 through a 330 ohm resistor. It blinked at 1000 ms ON / 1000 ms OFF. Pin 8 measured 4.95V when HIGH and 0.02V when LOW. The wiring is shown in `evidence/breadboard_photo.jpg`, and the behavior is recorded in `test_logs/test_log.md`.”

This is strong because it includes:

- Component.
- Pin.
- Resistor.
- Behavior.
- Measurement.
- File references.
- Test evidence.

---

## 10. What Good Evidence Looks Like

Good evidence is:

1. Clear.
2. Relevant.
3. Named properly.
4. Connected to a requirement.
5. Easy to find.
6. Easy to understand.
7. Honest.
8. Reviewable without verbal explanation.

### Good photo evidence

A good breadboard photo should:

- Be clear and not blurry.
- Show the Arduino and breadboard.
- Show LED connections.
- Show resistors.
- Show ground connection.
- Be taken with enough light.
- Avoid hiding wires under hands or tools.
- Be accompanied by a caption or evidence index entry.

### Good measurement evidence

A good measurement record should include:

- What was measured.
- Where the black probe was placed.
- Where the red probe was placed.
- Expected value.
- Actual value.
- Notes if the value was surprising.

### Good test evidence

A good test log should include:

- Test case ID.
- Description.
- Expected result.
- Actual result.
- Pass/fail.
- Evidence file.
- Notes.

### Good troubleshooting evidence

Good troubleshooting should include:

- Problem.
- Observation.
- Hypothesis.
- Test.
- Result.
- Fix.
- Lesson learned.

---

## 11. Evidence Naming Discipline

File names matter.

A reviewer should not see:

```text
IMG_0012.jpg
final.jpg
arduino_photo.png
new_test.md
stuff.md
```

Those names do not explain what the file proves.

Use descriptive names:

```text
breadboard_led_status_controller.jpg
multimeter_pin8_high_voltage.jpg
multimeter_pin8_low_voltage.jpg
week_01_test_log.md
week_01_measurement_table.md
troubleshooting_reversed_led.md
```

Recommended naming pattern:

```text
topic_component_result_or_purpose.extension
```

Examples:

```text
breadboard_led_status_controller.jpg
diagram_led_status_controller.png
measurement_pin8_high_voltage.jpg
measurement_arduino_5v_to_gnd.jpg
troubleshooting_missing_ground.md
```

A good file name saves the reviewer time.

Saving the reviewer time is a professional habit.

---

## 12. Evidence Folder Organization

Use this structure:

```text
week_01_electrical_foundations/
├── evidence/
│   ├── evidence_index.md
│   ├── breadboard_photo.jpg
│   ├── multimeter_measurement_photo.jpg
│   ├── github_repository_screenshot.png
│   └── optional_demo_video_link.md
├── diagrams/
│   └── circuit_diagram.png
├── test_logs/
│   ├── test_log.md
│   ├── measurement_table.md
│   └── timing_observations.md
└── docs/
    └── troubleshooting_notes.md
```

Evidence is not only stored in the `evidence/` folder. Evidence appears across the project.

The `evidence/` folder should contain photos, screenshots, and visual proof.

The `test_logs/` folder should contain structured validation.

The `docs/` folder should contain explanation and analysis.

The `diagrams/` folder should contain design proof.

---

## 13. Evidence Index

The evidence index is the map of proof.

Create:

```text
evidence/evidence_index.md
```

Use this template:

```markdown
# Week 01 Evidence Index

| Evidence ID | File | Evidence Type | What It Proves | Related Requirement |
|---|---|---|---|---|
| E-01 | `diagrams/circuit_diagram.png` | Diagram | Shows intended LED wiring with pins, resistors, and GND | Circuit diagram required |
| E-02 | `evidence/breadboard_photo.jpg` | Photo | Shows physical breadboard implementation | Breadboard photo required |
| E-03 | `test_logs/measurement_table.md` | Measurement log | Shows recorded voltage values | Voltage measurement required |
| E-04 | `test_logs/test_log.md` | Test log | Shows expected vs actual behavior | Required test cases |
| E-05 | `docs/troubleshooting_notes.md` | Troubleshooting record | Shows structured problem-solving | Troubleshooting required |
| E-06 | `code/led_status_controller/led_status_controller.ino` | Source code | Shows embedded control logic | Source code required |
```

The evidence index helps a mentor review the work quickly.

---

## 14. How to Capture Photo Evidence

Photo evidence is common in hardware projects, but it must be useful.

### Before taking the photo

Check:

```text
[ ] The circuit is visible.
[ ] The lighting is good.
[ ] The image is not blurry.
[ ] The Arduino pins are visible or documented elsewhere.
[ ] The breadboard wiring is visible.
[ ] The LEDs and resistors are visible.
[ ] The ground connection is visible.
[ ] The photo does not hide important details.
```

### Photo caption template

Every important photo should have a caption in the evidence index or README.

Example:

```text
This photo shows the Week 01 LED Status Controller on a breadboard. LED 1 is connected to Arduino pin 8 through a 330 ohm resistor. LED 2 is connected to Arduino pin 9 through a separate 330 ohm resistor. Both LEDs return to Arduino GND.
```

### Common photo mistakes

| Mistake | Why It Is a Problem |
|---|---|
| Photo is blurry | Reviewer cannot inspect wiring |
| Photo is too close | Full circuit path is not visible |
| Photo is too far | Component details are unclear |
| Wires hide the components | Reviewer cannot trace path |
| No caption | Reviewer does not know what to look for |
| Wrong file name | Reviewer cannot identify purpose |

---

## 15. How to Capture Measurement Evidence

Measurements are stronger than guesses.

For Week 01, the intern must measure voltage.

### Required measurement behavior

For every measurement, record:

1. Measurement name.
2. Expected value.
3. Actual value.
4. Black probe location.
5. Red probe location.
6. Notes.
7. Evidence file if available.

### Measurement example

| Measurement | Expected | Actual | Black Probe | Red Probe | Notes |
|---|---:|---:|---|---|---|
| Arduino 5V to GND | ~5.0V | 4.98V | Arduino GND | Arduino 5V | Board powered by USB |
| Pin 8 HIGH to GND | ~5.0V | 4.95V | Arduino GND | Pin 8 | LED ON state |
| Pin 8 LOW to GND | ~0.0V | 0.02V | Arduino GND | Pin 8 | LED OFF state |

### Why probe location matters

Voltage is measured between two points.

A beginner may say:

> “I measured pin 8.”

A stronger intern says:

> “I measured pin 8 relative to GND.”

That is more precise.

### Common measurement mistakes

| Mistake | Consequence |
|---|---|
| Wrong meter mode | Reading may be wrong |
| Measuring voltage without a reference point | Result is unclear |
| Moving probes during reading | Measurement may be unstable |
| Forgetting expected value | Intern cannot judge if reading makes sense |
| Recording only “good” | Evidence becomes vague |
| Not taking notes | Future reviewer cannot understand context |

---

## 16. How to Capture Test Evidence

Testing is how the intern proves that the system behavior matches the requirement.

A test is not simply “I looked at it.”

A test has:

1. A purpose.
2. An expected result.
3. An actual result.
4. A pass/fail decision.
5. Evidence.
6. Notes.

### Test log template

Create:

```text
test_logs/test_log.md
```

Use:

```markdown
# Week 01 Test Log

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Code uploads successfully | Upload completes without error | | | | |
| TC-02 | LED 1 blinks at 1 second interval | LED 1 turns ON/OFF every 1 second | | | | |
| TC-03 | LED 1 timing changes correctly | Timing changes are visible | | | | |
| TC-04 | LED 2 follows assigned behavior | LED 2 blinks differently than LED 1 | | | | |
| TC-05 | Output pin HIGH voltage measured | Pin reads near 5V | | | | |
| TC-06 | Output pin LOW voltage measured | Pin reads near 0V | | | | |
| TC-07 | Circuit diagram matches breadboard wiring | Diagram and photo align | | | | |
| TC-08 | Each LED has its own resistor | Each LED has current limiting | | | | |
| TC-09 | Troubleshooting item documented | Troubleshooting log is complete | | | | |
```

### Strong test note example

Weak:

```text
Pass.
```

Strong:

```text
Pass. LED 1 blinked using 1000 ms ON / 1000 ms OFF timing. Behavior matched the code. Evidence supported by `code/led_status_controller/led_status_controller.ino` and observation recorded in `test_logs/timing_observations.md`.
```

---

## 17. How to Capture Troubleshooting Evidence

Troubleshooting evidence proves that the intern can investigate instead of guessing.

Use this method:

```text
Problem → Observation → Hypothesis → Test → Result → Fix → Lesson Learned
```

Create:

```text
docs/troubleshooting_notes.md
```

Use:

```markdown
# Week 01 Troubleshooting Notes

## Issue 1 — [Short Name]

### Problem

### Observation

### Hypothesis

### Test

### Result

### Fix

### Lesson Learned

### Evidence
```

### Example

```markdown
## Issue 1 — LED 1 Did Not Turn On

### Problem
LED 1 did not turn on after uploading the first blink sketch.

### Observation
The Arduino upload completed successfully. LED 2 was not connected yet. LED 1 remained off.

### Hypothesis
The LED may be reversed or the circuit path may be incomplete.

### Test
I measured pin 8 relative to GND when the code set the pin HIGH. The meter showed 4.95V. I inspected the LED orientation and found the cathode was connected toward the pin instead of GND.

### Result
The output pin worked, but the LED was reversed.

### Fix
I rotated the LED so the anode connected toward the resistor and pin 8, and the cathode connected toward GND.

### Lesson Learned
A working output pin does not guarantee the LED is wired correctly. Polarity must be verified.

### Evidence
- `evidence/breadboard_photo_corrected.jpg`
- `test_logs/measurement_table.md`
```

---

## 18. How to Capture Code Evidence

Source code is evidence only if it is understandable and connected to the system behavior.

Save the Arduino sketch here:

```text
code/led_status_controller/led_status_controller.ino
```

The source code should include:

- Header comment.
- Pin assignments.
- Meaningful variable names.
- Timing values.
- Comments explaining major behavior.

### Code evidence checklist

```text
[ ] The file is saved in the correct folder.
[ ] The file name is clear.
[ ] The code compiles.
[ ] The code was uploaded to the board.
[ ] The code matches the pin assignments in the circuit diagram.
[ ] The code includes meaningful variable names.
[ ] The code includes comments.
[ ] The test log references the code behavior.
```

### Weak code evidence

```cpp
int x = 8;
int y = 9;
```

### Stronger code evidence

```cpp
const int statusLedPin = 8;
const int activityLedPin = 9;
```

The stronger version explains the purpose of each pin.

---

## 19. How to Capture Diagram Evidence

A circuit diagram is not just art. It is design evidence.

The diagram should show what the intern intended to build.

Save:

```text
diagrams/circuit_diagram.png
```

### Diagram requirements

```text
[ ] Arduino board or pin labels are shown.
[ ] LED 1 and LED 2 are labeled.
[ ] Resistor values are shown.
[ ] GND is shown.
[ ] Digital pins are shown.
[ ] The diagram matches the breadboard photo.
[ ] The diagram is readable.
```

### Why the diagram must match the photo

The diagram shows intent.

The photo shows implementation.

If they do not match, the reviewer may ask:

> “Which one is the real circuit?”

That is a valid engineering concern.

---

## 20. How to Capture GitHub Evidence

GitHub evidence proves that the intern organized work over time.

Required files:

```text
evidence/github_repository_screenshot.png
docs/git_commit_history.md
```

The commit history should show progress.

### Strong commit sequence

```text
Create Week 01 repository structure
Add engineering evidence session notes
Add LED resistor calculation
Add LED status controller Arduino code
Add circuit diagram and breadboard photo
Add voltage measurements and test log
Add troubleshooting notes and weekly report
```

### Weak commit sequence

```text
final
update
stuff
more stuff
```

A strong commit history tells the story of the work.

A weak commit history hides the story.

---

## 21. Practice Ladder

The practice ladder is designed to measure how deeply the intern understands engineering evidence.

### Level 1 — Easy: Capture Basic Evidence

Complete:

1. Take one clear photo of the breadboard.
2. Save it as:

```text
evidence/breadboard_photo.jpg
```

3. Write one sentence explaining what the photo shows.

Expected result:

```text
The intern can capture simple proof that the circuit was physically built.
```

### Level 2 — Intermediate: Label and Explain Evidence

Complete:

1. Write a caption for the breadboard photo.
2. Identify:
   - Which pin controls LED 1.
   - Which pin controls LED 2.
   - Where GND is connected.
   - Where the resistors are located.
3. Save the caption in:

```text
evidence/evidence_index.md
```

Expected result:

```text
The intern can connect visual evidence to technical explanation.
```

### Level 3 — Advanced: Build an Evidence Index

Create a complete evidence index:

```markdown
# Week 01 Evidence Index

| Evidence ID | File | Evidence Type | What It Proves | Related Requirement |
|---|---|---|---|---|
| E-01 | `evidence/breadboard_photo.jpg` | Photo | Shows physical wiring | Breadboard photo required |
| E-02 | `diagrams/circuit_diagram.png` | Diagram | Shows intended circuit design | Circuit diagram required |
| E-03 | `test_logs/measurement_table.md` | Measurement log | Shows voltage readings | Voltage measurement required |
| E-04 | `test_logs/test_log.md` | Test log | Shows validation results | Test cases required |
```

Expected result:

```text
The intern can organize evidence so a mentor can review it efficiently.
```

### Level 4 — Expert: Independent Evidence Review

Ask another person to review your repository without explaining it verbally.

The reviewer must answer:

1. What was built?
2. What requirement does each evidence file support?
3. Where is the circuit design?
4. Where is the physical build proof?
5. Where are the measurements?
6. Where are the test results?
7. Where is the troubleshooting record?
8. What evidence is missing or unclear?

Then improve the repository based on the review.

Expected result:

```text
The intern can make evidence independently reviewable.
```

---

## 22. Apply This Session to the Main Lab

During the LED Status Controller lab, do not wait until the end to collect evidence.

Collect evidence as the work happens.

### Evidence capture timeline

| Lab Moment | Evidence to Capture |
|---|---|
| Before building | Folder structure, README, planned requirements |
| After resistor calculation | Calculation note |
| After wiring LED 1 | Breadboard photo |
| After code upload | Code file and test result |
| After timing change | Timing observation log |
| After adding LED 2 | Updated photo and code |
| During measurement | Measurement table and optional photo |
| During troubleshooting | Troubleshooting notes |
| At final review | Evidence index and weekly report |

Professional work is easier when evidence is collected along the way.

Waiting until the end creates missing details.

---

## 23. Required Evidence for This Session

Save these files:

```text
evidence/evidence_index.md
evidence/breadboard_photo.jpg
evidence/multimeter_measurement_photo.jpg
diagrams/circuit_diagram.png
test_logs/test_log.md
test_logs/measurement_table.md
docs/troubleshooting_notes.md
docs/git_commit_history.md
```

Optional but recommended:

```text
evidence/github_repository_screenshot.png
evidence/demo_video_link.md
evidence/breadboard_photo_labeled.png
```

---

## 24. Validation Checklist

Before submitting Session 04, verify:

```text
[ ] I understand that evidence answers “How do we know?”
[ ] My evidence files use clear names.
[ ] My breadboard photo is clear.
[ ] My circuit diagram is readable.
[ ] My measurement table includes expected and actual values.
[ ] My test log includes expected result, actual result, pass/fail, and evidence.
[ ] My troubleshooting notes use the required structure.
[ ] My evidence index explains what each file proves.
[ ] My evidence supports the Week 01 requirements.
[ ] Another person can review the repository without verbal explanation.
```

---

## 25. Common Mistakes and Corrections

| Mistake | Why It Is Weak | Correction |
|---|---|---|
| Only saying “it worked” | No proof | Add test log, measurement, and evidence file |
| Taking blurry photos | Wiring cannot be inspected | Retake photo with better lighting |
| Using vague file names | Reviewer cannot identify purpose | Rename files clearly |
| Missing measurement context | Reading has no meaning | Record black probe, red probe, expected, actual |
| Empty test log | No validation proof | Fill actual result and pass/fail |
| Diagram does not match photo | Design and build conflict | Update diagram or explain difference |
| Troubleshooting not documented | Learning is invisible | Use the troubleshooting template |
| Evidence saved outside repo | Reviewer cannot find it | Store evidence in required folders |
| Only final evidence captured | Process is hidden | Capture evidence throughout the lab |

---

## 26. Consequences of Poor Evidence

Without evidence, work becomes difficult to trust.

An intern may have done the work, but a reviewer cannot confirm it.

In professional settings, undocumented work can:

- Delay teams.
- Create safety risks.
- Force others to repeat testing.
- Hide design mistakes.
- Make debugging harder.
- Weaken internship performance reviews.
- Reduce confidence in the intern’s technical maturity.

Poor evidence can make strong work look weak.

Strong evidence can make beginner work look disciplined, honest, and reviewable.

---

## 27. Mentor Review Questions

A mentor or self-review should ask:

1. What evidence proves the circuit was built?
2. What evidence proves the code worked?
3. What evidence proves the measurements were taken?
4. What evidence proves each LED had a resistor?
5. What evidence proves the test cases were performed?
6. What evidence proves troubleshooting happened?
7. What file should I open first to understand the evidence?
8. Is there any claim in the README that does not have evidence?
9. Are any evidence files unclear, blurry, missing, or poorly named?
10. Could another intern reproduce the lab using this repository?

If the intern cannot answer these questions, Session 04 is not complete.

---

## 28. Reflection Prompt

Write 150–250 words:

> Before this session, I thought evidence meant...
>
> Now I understand that engineering evidence means...
>
> The strongest evidence I captured this week was...
>
> One evidence gap I still need to improve is...

Requirements:

- Mention at least one photo.
- Mention at least one measurement.
- Mention at least one test log or troubleshooting note.
- Explain how evidence changes confidence in the work.

---

## 29. Interview Explanation

Use this as a model, but personalize it with your real work:

> “In Week 01, I learned that engineering evidence is what makes technical work reviewable. I documented the LED Status Controller with source code, a circuit diagram, breadboard photos, voltage measurements, test logs, troubleshooting notes, GitHub commit history, and an evidence index. This helped me prove not only that the circuit worked, but also how it was built, tested, measured, and improved.”

A stronger version includes specifics:

> “For example, I measured Arduino pin 8 at 4.95V when HIGH and 0.02V when LOW, saved the values in my measurement table, and connected that result to my test case for LED 1 behavior.”

---

## 30. Completion Criteria

Session 04 is complete only when:

```text
[ ] The intern can explain what engineering evidence means.
[ ] The intern can explain why evidence matters professionally.
[ ] The repository includes an evidence index.
[ ] The repository includes photo evidence.
[ ] The repository includes measurement evidence.
[ ] The repository includes test evidence.
[ ] The repository includes troubleshooting evidence.
[ ] Evidence files are named clearly.
[ ] Evidence is connected to requirements.
[ ] Another person can review the evidence without verbal explanation.
```

---

## 31. Closing Mentor Note

Evidence is not paperwork.

Evidence is how an engineer earns trust.

When you document clearly, you are telling the mentor:

> “I respect your time. I understand the work. I can prove what I did. I am learning how to operate like an intern.”

That mindset matters.

A small LED circuit may seem simple, but the habits you build here scale into larger engineering systems.

Today it is an LED.

Later it may be a robot, a motor controller, a sensor network, a safety circuit, or a production system.

The discipline is the same:

```text
Build carefully.
Test honestly.
Measure clearly.
Document completely.
Explain professionally.
```

That is the ORION standard.
