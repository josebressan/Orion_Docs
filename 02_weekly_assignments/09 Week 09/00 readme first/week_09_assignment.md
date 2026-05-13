# Week 09 Assignment - Capstone Engineering Prototype Build

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 09  
**Assignment:** Build, validate, document, and explain a Capstone Engineering Prototype  
**Main Lab:** Capstone Engineering Prototype Build  
**Required Output:** A complete, reviewable GitHub repository with source code, scope notes, architecture, issue tracking, evidence, and a weekly report

---

## 1. Assignment Purpose

This assignment teaches the intern how to execute a capstone prototype with scope discipline and reviewable engineering evidence.

The goal is not only to build the most ambitious idea.

The goal is to practice a complete workflow:

```text
Define -> Scope -> Build -> Track -> Test -> Present -> Improve
```

A large idea is a starting point.

A smaller, reviewable, testable capstone with honest issue tracking and evidence is internship-ready engineering practice.

---

## 2. Career-Relevance Purpose

In a real internship, an engineer may ask:

- What problem does the capstone solve?
- What is the minimum viable prototype?
- What issue blocked progress most?
- What tradeoff mattered most?
- What test proves the capstone works?
- What is still unfinished?

This assignment gives the intern practice answering those questions with scope notes, issue logs, tests, and evidence instead of promises.

---

## 3. Learning Objectives

By completing this assignment, the intern will be able to:

1. Define a realistic capstone problem.
2. Scope a minimum viable prototype.
3. Build the prototype iteratively.
4. Track issues and tradeoffs.
5. Create a capstone test plan.
6. Capture demo evidence.
7. Explain limitations honestly.
8. Prepare for the final review.

---

## 4. Required Materials and Tools

| Material or Tool | Required? | Purpose |
|---|---:|---|
| Microcontroller board and selected capstone hardware | Yes | Hosts the capstone build. |
| Sensors, outputs, and optional network path | As needed | Support the selected prototype scope. |
| Breadboard, jumper wires, and power components | Yes | Support physical integration. |
| Git and GitHub | Yes | Track milestone progress and reviewability. |
| Diagramming or slide tool | Recommended | Supports review preparation. |

---

## 5. Required Concepts

The intern must complete or review these sessions before final submission:

1. Capstone problem definition and scope control.
2. Requirements prioritization and minimum viable prototype.
3. Architecture planning and subsystem integration.
4. Issue tracking, tradeoffs, and iteration discipline.
5. Test plans, demo flow, and evidence capture.
6. Prototype build execution and risk management.
7. Capstone review readiness and presentation drafting.

---

## 6. Main Project: Capstone Engineering Prototype

Build a Capstone Engineering Prototype.

### Functional requirements

| Requirement ID | Requirement |
|---|---|
| R-01 | The capstone must have a defined problem statement. |
| R-02 | The capstone must have a minimum viable prototype scope. |
| R-03 | The project must include architecture notes and a diagram. |
| R-04 | The project must include a requirement set. |
| R-05 | The project must include issue tracking. |
| R-06 | The project must include at least one documented tradeoff. |
| R-07 | The project must include a test plan and test log. |
| R-08 | The project must include demo evidence. |
| R-09 | The project must include final review readiness notes. |
| R-10 | The repository must contain a weekly report. |
| R-11 | The Git commit history must show meaningful checkpoints across scope, build, test, and review preparation. |

---

## 7. Required Folder Structure

Create this structure in GitHub:

```text
orion-engineering-labs/
└── week_09_capstone_prototype/
    ├── README.md
    ├── code/
    │   └── capstone_engineering_prototype/
    │       └── capstone_engineering_prototype.ino
    ├── diagrams/
    │   ├── architecture_diagram.png
    │   └── wiring_diagram.png
    ├── docs/
    │   ├── capstone_proposal.md
    │   ├── scope_definition.md
    │   ├── requirements.md
    │   ├── architecture_notes.md
    │   ├── issue_log.md
    │   ├── tradeoff_notes.md
    │   ├── test_plan.md
    │   ├── presentation_outline.md
    │   ├── debugging_notes.md
    │   └── git_commit_history.md
    ├── evidence/
    │   ├── evidence_index.md
    │   └── demo_capture.md
    ├── test_logs/
    │   └── test_log.md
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
| 01 | `01_capstone_problem_definition_and_scope_control.md` | Define the capstone target clearly. |
| 02 | `02_requirements_prioritization_and_minimum_viable_prototype.md` | Focus the capstone on a realistic build. |
| 03 | `03_architecture_planning_and_subsystem_integration.md` | Structure the capstone as a system. |
| 04 | `04_issue_tracking_tradeoffs_and_iteration_discipline.md` | Track blockers, decisions, and iteration honestly. |
| 05 | `05_test_plans_demo_flow_and_evidence_capture.md` | Build the validation and demo path. |
| 06 | `06_prototype_build_execution_and_risk_management.md` | Execute the capstone responsibly. |
| 07 | `07_capstone_review_readiness_and_presentation_drafting.md` | Prepare the final review story. |

---

## 9. Step-by-Step Assignment Procedure

## Step 1 - Define the capstone problem and scope

Write the capstone proposal and minimum viable prototype scope.

### Evidence to save

```text
README.md
docs/capstone_proposal.md
docs/scope_definition.md
```

---

## Step 2 - Create the architecture and requirement set

Describe the system structure and core requirements.

### Evidence to save

```text
docs/architecture_notes.md
diagrams/architecture_diagram.png
docs/requirements.md
```

---

## Step 3 - Build the capstone prototype and track issues

Build the system while maintaining the issue log and tradeoff notes.

### Evidence to save

```text
code/capstone_engineering_prototype/capstone_engineering_prototype.ino
docs/issue_log.md
docs/tradeoff_notes.md
```

---

## Step 4 - Create the test plan and test log

Define the tests and capture the results.

### Evidence to save

```text
docs/test_plan.md
test_logs/test_log.md
```

---

## Step 5 - Capture demo evidence

Preserve the capstone behavior in a reviewer-facing demo record.

### Evidence to save

```text
evidence/demo_capture.md
```

---

## Step 6 - Prepare the capstone review outline

Draft the story for the final engineering review.

### Evidence to save

```text
docs/presentation_outline.md
```

---

## Step 7 - Complete the weekly report

Explain not only what was built, but also how scope, issues, and test evidence shaped the result.

### Evidence to save

```text
weekly_report.md
```

---

## 10. Required Test Cases

| Test Case | Description | Expected Result | Actual Result | Pass/Fail | Evidence | Notes |
|---|---|---|---|---|---|---|
| TC-01 | Capstone starts correctly | The prototype powers up and begins its expected startup behavior |  |  |  |  |
| TC-02 | Core sensor/input path works | The main input or sensing behavior works as intended |  |  |  |  |
| TC-03 | Core output/response path works | The system responds in its intended way |  |  |  |  |
| TC-04 | Minimum viable prototype behavior is demonstrated | The MVP scope is actually represented in the build |  |  |  |  |
| TC-05 | Demo flow works | The planned review/demo sequence can be shown |  |  |  |  |
| TC-06 | Main issue or limitation is documented | The review package acknowledges a real constraint |  |  |  |  |
| TC-07 | Evidence package is complete | The main proof files exist and are coherent |  |  |  |  |

---

## 11. Required Validation

Before the week is considered complete, confirm all of the following:

1. The problem statement and MVP scope are documented.
2. Architecture and requirements are documented.
3. The issue log and tradeoff notes exist.
4. The test plan and test log exist.
5. Demo evidence exists.
6. Review readiness notes exist.
7. The Git commit history shows meaningful progress from scope through validation.

---

## 12. Required Evidence

Required proof files:

1. `README.md`
2. `code/capstone_engineering_prototype/capstone_engineering_prototype.ino`
3. `diagrams/architecture_diagram.png`
4. `diagrams/wiring_diagram.png`
5. `docs/capstone_proposal.md`
6. `docs/scope_definition.md`
7. `docs/requirements.md`
8. `docs/architecture_notes.md`
9. `docs/issue_log.md`
10. `docs/tradeoff_notes.md`
11. `docs/test_plan.md`
12. `docs/presentation_outline.md`
13. `docs/debugging_notes.md`
14. `docs/git_commit_history.md`
15. `evidence/evidence_index.md`
16. `evidence/demo_capture.md`
17. `test_logs/test_log.md`
18. `weekly_report.md`

---

## 13. Required Deliverables

1. Week 09 README.
2. Source code.
3. Capstone proposal.
4. Scope definition.
5. Architecture notes and diagram.
6. Requirements list.
7. Issue log.
8. Tradeoff notes.
9. Test plan and log.
10. Demo evidence.
11. Presentation outline.
12. Weekly report.
13. Git commit history.

---

## 14. Weekly Report Requirements

Create `weekly_report.md` with these sections:

1. Summary.
2. Technical concepts practiced.
3. Capstone scope and requirements.
4. Architecture and build story.
5. Test and evidence summary.
6. Issue log and tradeoffs.
7. Lessons learned.
8. Final review readiness.
9. Career connection.
10. Next week preparation.

---

## 15. Mentor Review Questions

1. What problem does the capstone solve?
2. What is the MVP scope?
3. What issue blocked progress most?
4. What tradeoff mattered most?
5. What test proves the capstone behavior?
6. What remains unfinished?

---

## 16. Intern Reflection Prompt

Write 150-250 words answering:

> This week I became a stronger engineering intern because...

The response must include specific technical details from this week. Avoid generic statements like "I learned a lot" or "it was interesting."

---

## 17. Stretch Challenges

Complete one stretch challenge if the core assignment is complete:

### Option 1

Add one secondary feature without breaking scope discipline.

### Option 2

Create a quick risk register.

### Option 3

Create a one-page capstone summary sheet.

---

## 18. Interview Talking Point

> During Week 09, I built a capstone engineering prototype with defined scope, issue tracking, validation evidence, and review-readiness notes instead of only adding features without structure.

---

## 19. Completion Criteria

Week 09 is complete only when:

- the capstone prototype exists or the incomplete areas are documented honestly
- required evidence is saved in the repository
- tests are completed or exceptions are explained
- issue and tradeoff notes are included
- the weekly report is complete
- the intern can explain the capstone scope and unfinished work without avoiding details

---

## 20. Definition of Done

Week 09 is done when a reviewer can open the repository and understand:

1. what the capstone is trying to solve
2. what the MVP includes
3. how the prototype is structured
4. what was tested
5. what worked
6. what issues appeared
7. what tradeoffs were made
8. what remains for the final review