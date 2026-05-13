# Project Templates Guide

## Purpose

This folder contains the reusable templates that help the intern turn technical work into reviewable engineering evidence.

These templates are not all used with the same intensity every week.

The right pattern is to use the smallest set of templates needed for the current week and then expand the documentation package as the projects become more complex.

## Core Weekly Templates

Use these in most weeks:

1. `01_engineering_notebook_template.md`
2. `02_weekly_report_template.md`
3. `02_supporting_templates/test_log_template.md`

## Add When the Work Becomes More Complex

Use these once the project has multiple subsystems, multiple requirements, or a design review need:

1. `03_test_plan_template.md`
2. `04_architecture_document_template.md`
3. `02_supporting_templates/mentor_review_template.md`

## Typical Usage by Program Phase

| Program stage | Templates to prioritize |
|---|---|
| Weeks 1-2 | notebook, weekly report, test log |
| Weeks 3-4 | notebook, weekly report, test log, architecture template when multiple sensors or interfaces appear |
| Weeks 5-6 | notebook, weekly report, test log, test plan, architecture template |
| Weeks 7-10 | all major templates, especially architecture, test plan, mentor review, and weekly report |

## Workflow Recommendation

Use this sequence when building a serious project:

```text
Notebook during the work → Test log during validation → Architecture/test plan when the system grows → Weekly report after the work is complete → Mentor review at the end
```

## Common Mistake to Avoid

Do not wait until the end of the week and then try to reconstruct everything from memory.

The notebook and test log are the raw engineering record.

The weekly report is the polished explanation built from that record.