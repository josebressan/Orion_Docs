# Week 07 Assignment - Engineering Documentation & Design Review Package

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 07  
**Assignment:** Build, validate, document, and explain an Engineering Design Review Package  
**Main Lab:** Engineering Design Review Package  
**Required Output:** A complete, reviewable GitHub repository with requirements, architecture, traceability, review notes, evidence, and a weekly report

---

## 1. Assignment Purpose

This assignment teaches the intern how to convert prior technical work into a professional engineering design review package.

The goal is not only to create more documents.

The goal is to practice a complete workflow:

```text
Select -> Define -> Structure -> Validate -> Review -> Revise -> Explain
```

A project with code only is a starting point.

A project with requirements, architecture, design decisions, test traceability, and mentor review notes is internship-ready engineering communication.

---

## 2. Career-Relevance Purpose

In a real internship, an engineer may ask:

- What problem does the system solve?
- Which requirement matters most?
- How does the architecture work?
- What tradeoff shaped the design?
- What evidence proves the requirements were tested?
- What feedback changed the package?

This assignment gives the intern practice answering those questions with structured documentation instead of vague summaries.

---

## 3. Learning Objectives

By completing this assignment, the intern will be able to:

1. Write clear testable requirements.
2. Create a system architecture diagram.
3. Create a test plan.
4. Document design decisions and tradeoffs.
5. Create a requirement-to-test traceability matrix.
6. Improve a project README.
7. Prepare a short design review.
8. Document mentor feedback.

---

## 4. Required Materials and Tools

| Material or Tool | Required? | Purpose |
|---|---:|---|
| One completed project from Weeks 01-06 | Yes | Provides the system under review. |
| Markdown editor | Yes | Supports the review package files. |
| Diagramming tool | Yes | Creates the architecture diagram. |
| Git and GitHub | Yes | Track revision history and package quality. |
| Presentation software | Recommended | Supports the short design review. |

---

## 5. Required Concepts

The intern must complete or review these sessions before final submission:

1. Requirements and testable statements.
2. Architecture diagrams and system boundaries.
3. Design decisions, tradeoffs, and rationale.
4. Test plans, acceptance criteria, and traceability.
5. README quality and reproducible documentation.
6. Design reviews, presentations, and feedback loops.
7. Documenting mentor feedback and revision control.

---

## 6. Main Project: Engineering Design Review Package

Create an Engineering Design Review Package for one prior project.

### Functional requirements

| Requirement ID | Requirement |
|---|---|
| R-01 | One project from Weeks 01-06 must be selected. |
| R-02 | At least eight requirements must be written. |
| R-03 | An architecture diagram must be created. |
| R-04 | A traceability matrix must be created. |
| R-05 | At least five design decisions must be documented. |
| R-06 | A test plan must be created. |
| R-07 | The original README must be improved. |
| R-08 | A short design review outline must be prepared. |
| R-09 | Mentor feedback must be documented. |
| R-10 | The repository must contain a weekly report. |
| R-11 | The Git commit history must show meaningful checkpoints across package creation, review, and revision. |

---

## 7. Required Folder Structure

Create this structure in GitHub:

```text
orion-engineering-labs/
└── week_07_engineering_design_review/
    ├── README.md
    ├── diagrams/
    │   └── architecture_diagram.png
    ├── docs/
    │   ├── requirements.md
    │   ├── architecture_overview.md
    │   ├── design_decision_log.md
    │   ├── test_plan.md
    │   ├── traceability_matrix.md
    │   ├── design_review_outline.md
    │   ├── mentor_feedback_notes.md
    │   ├── updated_readme_checklist.md
    │   └── git_commit_history.md
    ├── evidence/
    │   ├── evidence_index.md
    │   └── design_review_capture.md
    └── weekly_report.md
```

Optional Git onboarding support file:

```text
docs/git_command_log.md
```

---

## 8. Required Session Set

| Session | File | Primary use in this assignment |
|---:|---|---|
| 01 | `01_requirements_and_testable_statements.md` | Write reviewable requirements. |
| 02 | `02_architecture_diagrams_and_system_boundaries.md` | Explain the system boundary and structure. |
| 03 | `03_design_decisions_tradeoffs_and_rationale.md` | Record why key choices were made. |
| 04 | `04_test_plans_acceptance_criteria_and_traceability.md` | Connect requirements to validation. |
| 05 | `05_readme_quality_and_reproducible_documentation.md` | Make the target project easier to reproduce. |
| 06 | `06_design_reviews_presentations_and_feedback_loops.md` | Prepare a concise technical review. |
| 07 | `07_documenting_mentor_feedback_and_revision_control.md` | Capture review feedback and revisions. |

---

## 9. Step-by-Step Assignment Procedure

## Step 1 - Select the target project

Choose one project from Weeks 01-06 and define the problem statement.

### Evidence to save

```text
README.md
docs/requirements.md
```

---

## Step 2 - Write at least eight requirements

Use requirement IDs and keep each statement testable.

### Evidence to save

```text
docs/requirements.md
```

---

## Step 3 - Create the architecture overview and diagram

Explain the main system boundary, parts, and flow.

### Evidence to save

```text
docs/architecture_overview.md
diagrams/architecture_diagram.png
```

---

## Step 4 - Record design decisions and tradeoffs

Write at least five design decision entries.

### Evidence to save

```text
docs/design_decision_log.md
```

---

## Step 5 - Create the test plan and traceability matrix

Link every important requirement to a planned test or evidence path.

### Evidence to save

```text
docs/test_plan.md
docs/traceability_matrix.md
```

---

## Step 6 - Improve the project README

Use the checklist to strengthen overview, setup, tests, and limitations.

### Evidence to save

```text
docs/updated_readme_checklist.md
evidence/design_review_capture.md
```

---

## Step 7 - Prepare the design review outline

Create a 5-7 minute review outline.

### Evidence to save

```text
docs/design_review_outline.md
```

---

## Step 8 - Conduct mentor review and document feedback

Capture what changed after the review.

### Evidence to save

```text
docs/mentor_feedback_notes.md
docs/git_commit_history.md
```

---

## Step 9 - Complete the weekly report

Explain not only the selected design, but why the package is more reviewable after Week 07.

### Evidence to save

```text
weekly_report.md
```

---

## 10. Required Test Cases

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Requirements are specific and testable | Requirements can be reviewed without guessing |  |  |  |  |
| TC-02 | Architecture diagram is readable | System boundary and flow are clear |  |  |  |  |
| TC-03 | Design decisions explain tradeoffs | Rationale is documented clearly |  |  |  |  |
| TC-04 | Test plan validates requirements | Requirement-to-test path exists |  |  |  |  |
| TC-05 | README supports reproduction | A reviewer can follow the setup story |  |  |  |  |
| TC-06 | Presentation outline is clear | Design review story is concise and logical |  |  |  |  |
| TC-07 | Mentor feedback is documented | Feedback and revision notes exist |  |  |  |  |

---

## 11. Required Validation

Before the week is considered complete, confirm all of the following:

1. A project from Weeks 01-06 is selected clearly.
2. At least eight requirements exist.
3. An architecture diagram exists.
4. A traceability matrix exists.
5. At least five design decisions exist.
6. The README improvement path is documented.
7. Mentor feedback is recorded.
8. The Git commit history shows meaningful progress from package creation through revision.

---

## 12. Required Evidence

Required proof files:

1. `README.md`
2. `docs/requirements.md`
3. `docs/architecture_overview.md`
4. `diagrams/architecture_diagram.png`
5. `docs/design_decision_log.md`
6. `docs/test_plan.md`
7. `docs/traceability_matrix.md`
8. `docs/design_review_outline.md`
9. `docs/mentor_feedback_notes.md`
10. `docs/updated_readme_checklist.md`
11. `docs/git_commit_history.md`
12. `evidence/evidence_index.md`
13. `evidence/design_review_capture.md`
14. `weekly_report.md`

---

## 13. Required Deliverables

1. Week 07 README.
2. Requirements document.
3. Architecture overview and diagram.
4. Design decision log.
5. Test plan.
6. Traceability matrix.
7. Updated project README checklist.
8. Design review outline.
9. Mentor feedback notes.
10. Weekly report.
11. Git commit history.

---

## 14. Weekly Report Requirements

Create `weekly_report.md` with these sections:

1. Summary.
2. Technical concepts practiced.
3. Requirements.
4. Architecture and design story.
5. Review package evidence.
6. Validation and traceability.
7. Mentor feedback and revisions.
8. Lessons learned.
9. Career connection.
10. Next week preparation.

---

## 15. Mentor Review Questions

1. What problem does the selected system solve?
2. Which requirement is most important?
3. Which requirement is hardest to test?
4. What tradeoff mattered most?
5. What evidence proves the system works?
6. What changed after review feedback?

---

## 16. Intern Reflection Prompt

Write 150-250 words answering:

> This week I became a stronger engineering intern because...

The response must include specific technical details from this week. Avoid generic statements like "I learned a lot" or "it was interesting."

---

## 17. Stretch Challenges

Complete one stretch challenge if the core assignment is complete:

### Option 1

Show a before and after documentation improvement.

### Option 2

Create a small risk register.

### Option 3

Write a short recruiter summary for the selected project.

---

## 18. Interview Talking Point

> During Week 07, I created an engineering design review package with requirements, architecture, design decisions, traceability, a test plan, and mentor review notes for one of my embedded systems projects.

---

## 19. Completion Criteria

Week 07 is complete only when:

- the design review package is complete and reviewable
- required evidence is saved in the repository
- traceability and requirements are documented clearly
- mentor feedback notes are included
- the weekly report is complete
- the intern can explain the selected project without reading directly from notes

---

## 20. Definition of Done

Week 07 is done when a reviewer can open the package and understand:

1. what project was selected
2. what requirements define it
3. how the architecture works
4. what tradeoffs were made
5. how the requirements are tested
6. what changed after review feedback
7. what the intern learned
8. how the work connects to engineering communication practice