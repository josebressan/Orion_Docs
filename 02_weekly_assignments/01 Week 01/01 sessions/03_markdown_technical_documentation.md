# Session 03 — Markdown Technical Documentation

> ORION rule: do not treat this as a definition-only topic. Learn it, practice it, apply it, validate it, document it, and explain it like an intern.

---

## 1. Session Mission

The mission of this session is to teach the intern how to use Markdown to turn technical work into readable, reviewable engineering documentation.

In ORION, Markdown is not decoration. It is the format used to make work visible to mentors, teammates, reviewers, and future interviewers.

This session matters because a strong build with weak documentation often looks incomplete, unreliable, or impossible to reproduce.

---

## 2. What This Concept Means

Markdown is a lightweight plain-text format used to write structured documents without needing complex formatting software.

Markdown files usually end with `.md`.

Platforms such as GitHub render Markdown into readable pages while still keeping the source file easy to edit, compare, and store in version control.

Markdown allows you to create:

- headings
- paragraphs
- bullet lists
- numbered lists
- tables
- links
- images
- code blocks
- checklists
- structured notes tied to exact file paths

---

## 3. Why This Matters

Technical work that cannot be understood is incomplete from a professional point of view.

Markdown matters because it helps the intern explain:

- what was built
- how it works
- what was tested
- what evidence exists
- what failed and how it was fixed
- what another reviewer must do to reproduce the work

In ORION, Markdown is used in:

- README files
- weekly reports
- test logs
- troubleshooting notes
- concept notes
- measurement tables
- evidence indexes

If those files are weak, the technical work becomes difficult to review even if the circuit or code is correct.

---

## 4. Historical or Origin Context

Markdown was created in the early 2000s by John Gruber, with important input from Aaron Swartz, to solve a practical problem: people needed a way to write text that remained readable in plain form but could also be rendered cleanly for the web.

That design goal matters in engineering. Engineers often need documentation that is:

- readable as raw text
- easy to edit in any code editor
- safe to store in version control
- easy to compare across revisions
- portable across tools and platforms

Markdown became popular because it respects both humans and tooling.

---

## 5. Professional Context

Markdown is widely used in professional engineering environments because it fits naturally into GitHub-based and repository-based workflows.

Engineers use Markdown for:

- project README files
- design notes
- lab notes
- test procedures
- issue documentation
- troubleshooting logs
- release notes
- internal runbooks

A Markdown file can be reviewed in GitHub, edited in VS Code, compared across commits, and linked directly to code, images, logs, and measurements.

That makes Markdown part of engineering workflow, not only part of writing.

---

## 6. Core Vocabulary

| Term | Meaning | Week 01 Example |
|---|---|---|
| Markdown | Plain-text formatting language for structured documentation. | `README.md` |
| Heading | A label that creates document structure. | `## Test Results` |
| Bullet list | Unordered list of related items. | Materials list |
| Numbered list | Ordered sequence of steps or priorities. | Build procedure |
| Table | Structured grid for values and comparisons. | Measurement table |
| Inline code | Short code or file-path formatting inside a sentence. | `test_logs/test_log.md` |
| Code block | Multi-line code or command snippet. | Arduino code example |
| Relative path | File location written relative to the repository. | `evidence/breadboard_photo.jpg` |
| Evidence link | Reference to a file that proves a claim. | Diagram, screenshot, or test log |
| Rendered output | The formatted view shown by GitHub or other tools. | README displayed on GitHub |

---

## 7. Beginner-Friendly Explanation

Think of Markdown as a clean engineering notebook written in text.

Instead of clicking buttons in a word processor, you use simple text symbols to show structure.

For example:

- `#` makes a main heading
- `##` makes a section heading
- `-` makes a bullet list
- `` ` `` marks short code or file paths
- `|` helps create tables

Markdown is helpful because the raw file is still readable even before it is rendered.

That means a mentor can open the file in a text editor and still understand it.

---

## 8. Engineering-Level Explanation

Markdown is a documentation interface between engineering work and engineering review.

Good Markdown supports:

1. **Structure** — the reader can locate sections quickly.
2. **Traceability** — documentation can point to exact files, tests, and evidence.
3. **Version control** — changes are easy to compare in Git.
4. **Reproducibility** — another person can follow the written steps and inspect the same artifacts.
5. **Portability** — files remain usable across systems without vendor lock-in.

In Week 01, Markdown is how the intern makes the LED Status Controller reviewable.

| Documentation Element | Engineering Purpose |
|---|---|
| Headings | Organize the explanation so a reviewer can scan it quickly. |
| Tables | Present measurements, test cases, and pin assignments clearly. |
| Relative paths | Point to exact evidence and reduce ambiguity. |
| Code blocks | Preserve code, commands, or formulas accurately. |
| Lists | Break down procedures, requirements, or materials cleanly. |

---

## 9. Core Syntax, Rule, or Workflow

Use this Markdown workflow for ORION documentation:

```text
Structure the file → Explain the work clearly → Point to exact evidence → Keep paths accurate → Make the document reviewable
```

Essential syntax patterns:

| Syntax | Purpose | Week 01 Example |
|---|---|---|
| `# Title` | Main title | `# Week 01 Weekly Report` |
| `## Section` | Section heading | `## Test Results` |
| `- item` | Bullet list | Hardware list |
| `1. item` | Ordered list | Build steps |
| `` `path/file.md` `` | Inline path or code | `docs/troubleshooting_notes.md` |
| Triple backticks | Multi-line code, commands, or text blocks | Arduino sketch snippet |
| `| A | B |` | Table | Measurement table |
| `[text](url)` | Link | Documentation reference |
| `![alt](path)` | Image reference | Diagram or photo |

---

## 10. Line-by-Line or Part-by-Part Explanation

Consider this README fragment:

```markdown
# Week 01 — Electrical Foundations

## Project Summary

This project builds an LED Status Controller using an Arduino Uno, two LEDs, two resistors, and digital output pins.

## Evidence

- Breadboard photo: `evidence/breadboard_photo.jpg`
- Circuit diagram: `diagrams/circuit_diagram.png`
- Test log: `test_logs/test_log.md`
```

Part-by-part explanation:

| Part | Purpose | Why It Helps |
|---|---|---|
| `# Week 01 — Electrical Foundations` | Sets the document identity. | A reviewer immediately knows the scope. |
| `## Project Summary` | Creates a named section. | The reader can scan and navigate quickly. |
| Project summary paragraph | States what was built. | The reviewer understands the technical artifact before seeing details. |
| Evidence section | Points to proof artifacts. | Claims can be verified instead of trusted blindly. |
| Relative file paths | Show exact evidence locations. | Another person can open the same artifacts without guessing. |

---

## 11. Guided Examples

### Example 1 — Materials Table

```markdown
| Material | Quantity | Purpose |
|---|---:|---|
| Arduino Uno | 1 | Microcontroller |
| LED | 2 | Visual outputs |
| Resistor | 2 | Current limiting |
```

### Example 2 — Measurement Note

```markdown
## Measurement Results

| Measurement | Expected | Actual | Notes |
|---|---:|---:|---|
| Pin 8 HIGH to GND | ~5.0V | 4.96V | Within expected range |
| Pin 8 LOW to GND | ~0.0V | 0.01V | Matches expected LOW state |
```

### Example 3 — Troubleshooting Note

```markdown
## Troubleshooting

### Problem
LED 1 did not turn on.

### Observation
Code uploaded successfully, but the LED stayed dark.

### Hypothesis
The LED polarity may be reversed.

### Test
Reverse the LED orientation and retest.

### Result
The LED turned on and blinked as expected.
```

These examples show that Markdown is not only formatting. It is structured technical communication.

---

## 12. Practice Ladder

### Level 1 — Easy

#### A. Concept Check

Explain the difference between a heading, a bullet list, and a code block.

#### B. Technical Exercise

Create a small Markdown note with:

1. one main heading
2. one section heading
3. one bullet list
4. one sentence that includes a file path in inline code

#### C. Engineering Interpretation

Explain why even a small amount of structure makes a document easier to review.

#### D. Evidence to Save

Save the note in:

```text
docs/concept_notes.md
```

### Level 2 — Intermediate

#### A. Concept Check

Explain why tables are useful for measurements, materials, and test cases.

#### B. Technical Exercise

Create a Markdown table for materials and a second table for at least three test cases.

#### C. Engineering Interpretation

Explain what information becomes clearer when values are structured in a table instead of a paragraph.

#### D. Evidence to Save

Save the work in:

```text
test_logs/test_log.md
```

### Level 3 — Advanced

#### A. Concept Check

Explain why exact evidence paths make a project more reviewable.

#### B. Technical Exercise

Write a README section set with:

1. project overview
2. hardware used
3. software used
4. pin assignments
5. circuit description
6. test results
7. evidence links

#### C. Engineering Interpretation

Explain whether another person could understand the project from your documentation alone.

#### D. Evidence to Save

Save the work in:

```text
README.md
```

### Level 4 — Expert

#### A. Concept Check

Explain how Markdown supports reproducibility, version control, and engineering communication.

#### B. Technical Exercise

Write documentation that allows another intern to rebuild, upload, test, and inspect your Week 01 lab without asking you additional questions.

#### C. Engineering Interpretation

Evaluate whether your documentation proves the work or only describes it.

#### D. Evidence to Save

Save the work in:

```text
weekly_report.md
evidence/evidence_index.md
```

---

## 13. Apply This Session to the Weekly Lab

Use Markdown directly in the Week 01 LED Status Controller package.

Required application tasks:

1. Create a readable `README.md` with project summary, hardware list, pin assignments, and evidence paths.
2. Create `test_logs/test_log.md` with a structured test table.
3. Create `test_logs/measurement_table.md` with clear measured values.
4. Create `docs/troubleshooting_notes.md` using a structured troubleshooting flow.
5. Create `weekly_report.md` that explains results, evidence, and lessons learned.

If the Markdown structure is weak, the weekly lab becomes harder to review even if the physical system works.

---

## 14. Required Evidence

Save evidence in these exact files:

```text
README.md
weekly_report.md
test_logs/test_log.md
test_logs/measurement_table.md
docs/concept_notes.md
docs/troubleshooting_notes.md
evidence/evidence_index.md
```

What this evidence proves:

- `README.md` proves the project can be introduced and navigated clearly.
- `weekly_report.md` proves the work can be summarized professionally.
- `test_logs/test_log.md` proves validation was documented.
- `test_logs/measurement_table.md` proves measured values were structured clearly.
- `docs/troubleshooting_notes.md` proves failures were documented honestly.

---

## 15. Validation Checklist

- [ ] Headings are used logically and consistently.
- [ ] Lists are readable and support the explanation.
- [ ] Tables are formatted correctly.
- [ ] File paths match the actual repository structure.
- [ ] Evidence is referenced with exact paths.
- [ ] Code or command blocks are fenced properly.
- [ ] Another reviewer could find the major artifacts without guessing.

---

## 16. Common Mistakes

- Writing one large paragraph with no headings.
- Listing files without explaining what they prove.
- Using vague lines such as “it worked.”
- Forgetting to update paths after moving files.
- Using inconsistent heading levels.
- Pasting code without explanation.
- Treating Markdown like decoration instead of engineering communication.

---

## 17. Consequences of Misuse or Misunderstanding

Weak Markdown can hide strong work.

If documentation has no structure, no evidence links, no tables, and no explanation, the project may appear unfinished or unprofessional.

Poor Markdown can cause:

- unclear review feedback
- missing evidence during mentor review
- weaker portfolio quality
- difficulty explaining the project later
- wasted time for future reviewers or teammates

---

## 18. Mentor or Self-Review Questions

1. Can another person understand what was built from the documentation alone?
2. Are the most important files easy to find?
3. Do the documentation sections point to exact evidence?
4. Are measurements and tests structured clearly?
5. Does the writing explain the work, not only label it?
6. Would this documentation help during an interview discussion?

---

## 19. Reflection Prompt

Write 150 to 250 words answering these questions together:

- How did structured Markdown change the quality of your documentation?
- Which part of your Week 01 repository became easier to review after you improved the formatting?
- What would still confuse another reviewer if you stopped documenting too early?

---

## 20. Interview Explanation

> “I used Markdown to create readable technical documentation for my Week 01 project. My README explains the system and evidence paths, my test log captures validation, my measurement table records actual values, and my weekly report summarizes what I built, tested, fixed, and learned.”

Stronger version:

> “I treated Markdown as part of engineering workflow, not just formatting. I used it to make the repository reviewable, connect claims to evidence, and document tests, measurements, and troubleshooting in a way another person could follow.”

---

## 21. Completion Criteria

This session is complete when the intern can:

1. explain what Markdown is and why it matters in engineering work
2. create readable Markdown with headings, tables, code blocks, and exact file paths
3. document Week 01 evidence clearly enough for review
4. use Markdown to support reproducibility, not only appearance
5. explain the documentation choices professionally

---

## 22. Closing Mentor Note

Documentation quality often decides whether technical work looks disciplined or careless.

Markdown will not make weak engineering strong, but it will make strong engineering visible.

That visibility matters in mentorship, review, teamwork, and interviewing.
