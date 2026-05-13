# Week 09 - Capstone Engineering Prototype Build

**Program:** ORION Self-Guided Engineering Internship  
**Week:** 09  
**Theme:** Capstone scope control, prototype execution, issue tracking, and validation discipline  
**Main Lab:** Capstone Engineering Prototype Build  
**Audience:** Engineering interns preparing for embedded systems, IoT, robotics, automation, controls, or related technical internships  
**Delivery Standard:** Mentor-guided, beginner-friendly, evidence-driven, technically explainable, and internship-ready

---

## 1. Week Mission

This week teaches the intern how to move from concept and integration toward a real capstone prototype build with clear scope, validation, and honest tradeoff handling.

The intern will define the capstone problem, document the minimum viable prototype, create the architecture and test plan, build the prototype, track issues, record tradeoffs, capture demo evidence, and prepare the capstone for final review.

The visible result is practical: a capstone prototype exists in a reviewable and testable form.

The professional result is deeper: the intern learns that good capstone work is not only building more features. It is controlling scope, tracking issues, validating the prototype, and preparing a defendable engineering story.

By the end of the week, the intern should be able to say:

> "I built a capstone engineering prototype with a defined problem statement, scoped minimum viable product, issue tracking, architecture notes, a test plan, demo evidence, and documented tradeoffs and limitations."

---

## 2. Why This Week Matters Professionally

Capstone work often reveals whether an intern can prioritize, adapt, and finish something reviewable under constraints.

An intern who can keep scope realistic, record issues honestly, and defend the prototype with evidence is much closer to real engineering expectations than someone who keeps adding features without finishing the system story.

This week supports later work in:

- prototype delivery
- issue tracking
- project scoping
- test planning
- engineering presentations
- final portfolio packaging

---

## 3. Required Week Structure

The Week 09 work package is organized as a modular Markdown delivery.

```text
09 Week 09/
├── 00 readme first/
│   ├── PACKAGE_MANIFEST.md
│   ├── README.md
│   ├── week_09_learning_path.md
│   └── week_09_assignment.md
├── 01 sessions/
│   ├── 01_capstone_problem_definition_and_scope_control.md
│   ├── 02_requirements_prioritization_and_minimum_viable_prototype.md
│   ├── 03_architecture_planning_and_subsystem_integration.md
│   ├── 04_issue_tracking_tradeoffs_and_iteration_discipline.md
│   ├── 05_test_plans_demo_flow_and_evidence_capture.md
│   ├── 06_prototype_build_execution_and_risk_management.md
│   └── 07_capstone_review_readiness_and_presentation_drafting.md
├── 02 labs/
│   └── lab_01_capstone_engineering_prototype_build.md
├── 03 templates/
│   ├── architecture_notes_template.md
│   ├── capstone_proposal_template.md
│   ├── evidence_index_template.md
│   ├── git_command_log_template.md
│   ├── git_commit_history_template.md
│   ├── issue_log_template.md
│   ├── presentation_outline_template.md
│   ├── requirements_template.md
│   ├── scope_definition_template.md
│   ├── test_plan_template.md
│   ├── tradeoff_notes_template.md
│   ├── troubleshooting_log_template.md
│   └── weekly_report_template.md
├── 04 rubrics/
│   └── week_09_rubric.md
└── 05 references/
    └── week_09_references.md
```

---

## 4. Required Sessions

Complete the sessions in order.

| Session | Title | Primary Outcome |
|---:|---|---|
| 01 | Capstone Problem Definition and Scope Control | Define what the capstone will and will not do. |
| 02 | Requirements Prioritization and Minimum Viable Prototype | Focus the capstone on a realistic first version. |
| 03 | Architecture Planning and Subsystem Integration | Structure the capstone as a coherent system. |
| 04 | Issue Tracking, Tradeoffs, and Iteration Discipline | Make prototype problems visible and actionable. |
| 05 | Test Plans, Demo Flow, and Evidence Capture | Prove the capstone with a planned validation path. |
| 06 | Prototype Build Execution and Risk Management | Build while protecting time, scope, and stability. |
| 07 | Capstone Review Readiness and Presentation Drafting | Prepare the final review story. |

---

## 5. Required Lab

The required lab is:

```text
02 labs/lab_01_capstone_engineering_prototype_build.md
```

The intern must build a Capstone Engineering Prototype that satisfies the following:

1. Has a defined problem statement.
2. Has a minimum viable prototype scope.
3. Includes architecture and requirement notes.
4. Includes a test plan.
5. Includes issue tracking.
6. Includes at least one documented tradeoff.
7. Includes demo evidence.
8. Includes readiness notes for final review.

---

## 6. Required Evidence

Required evidence files:

```text
README.md
code/capstone_engineering_prototype/capstone_engineering_prototype.ino
diagrams/architecture_diagram.png
diagrams/wiring_diagram.png
docs/capstone_proposal.md
docs/scope_definition.md
docs/requirements.md
docs/architecture_notes.md
docs/issue_log.md
docs/tradeoff_notes.md
docs/test_plan.md
docs/presentation_outline.md
docs/debugging_notes.md
docs/git_commit_history.md
evidence/evidence_index.md
evidence/demo_capture.md
test_logs/test_log.md
weekly_report.md
```

Recommended supporting evidence:

```text
optional setup photo of the capstone prototype
optional docs/git_command_log.md when Git is still new or setup problems appear
```

---

## 7. Required Repository Structure for Intern Work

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

## 8. Recommended Sequence

1. Read this README.
2. Follow `week_09_learning_path.md`.
3. Complete each session in order.
4. Lock the minimum viable prototype scope before expanding features.
5. Build and track issues in parallel.
6. Capture demo evidence and review-readiness notes.
7. Complete the weekly report.

---

## 9. Estimated Time Commitment

Recommended time for Week 09:

| Phase | Estimated Time |
|---|---:|
| Capstone definition and scope | 1-2 hours |
| Prototype build and integration | 4-8 hours |
| Testing and issue tracking | 2-4 hours |
| Demo evidence and review prep | 2-3 hours |
| Documentation and closeout | 2-4 hours |

Total recommended time: **11-21 hours**.

---

## 10. Completion Criteria

Week 09 is complete only when:

1. The capstone problem and scope are documented clearly.
2. A minimum viable prototype exists.
3. The architecture and requirements are documented.
4. The test plan and test log exist.
5. Issues and tradeoffs are recorded.
6. Demo evidence exists.
7. Final review readiness notes exist.
8. The weekly report is complete.
9. The intern can explain what the capstone does, what it does not yet do, and why.

---

## 11. Closing Direction

This week is about disciplined progress.

A smaller, reviewable, testable capstone is stronger than a larger, unfinished one.