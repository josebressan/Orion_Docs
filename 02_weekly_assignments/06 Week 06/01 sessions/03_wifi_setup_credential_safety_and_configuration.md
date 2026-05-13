# Session 03 - Wi-Fi Setup, Credential Safety, and Configuration

## 1. Session Mission

Learn how to configure connected systems without publishing secrets or making the setup difficult to reproduce safely.

## 2. What This Concept Means

Configuration discipline means separating safe example configuration from real private configuration.

## 3. Why This Matters

Publishing real credentials is a preventable error and weak professional practice.

## 4. Historical or Origin Context

As connected projects became common, teams had to develop better ways to separate public examples from private secrets.

## 5. Professional Context

Credential handling matters in all connected systems, from small prototypes to production devices.

## 6. Core Vocabulary

- credential
- configuration
- example file
- secret
- public repository

## 7. Beginner-Friendly Explanation

The project should show another person how configuration works without exposing your real Wi-Fi or other private values.

## 8. Engineering-Level Explanation

The repository should contain safe configuration scaffolding, clear setup notes, and no real secrets.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Create example config -> Keep real config private -> Document usage -> Verify repository safety
```

## 10. Line-by-Line or Part-by-Part Explanation

`example config` shows the required fields.

`private config` stays outside the public repository.

## 11. Guided Examples

`config_example.h` can show placeholders for network name and password fields without exposing real values.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain why real credentials should not be committed.

#### B. Technical Exercise

Create the example configuration file.

#### C. Engineering Interpretation

Explain how another reviewer would still know what fields are required.

#### D. Evidence to Save

Save the file in `code/config_example.h`.

## 13. Apply This Session to the Weekly Lab

Create the example configuration and document how it relates to the real private settings.

## 14. Required Evidence

- `code/config_example.h`
- `docs/security_notes.md`

## 15. Validation Checklist

- Is there a safe example configuration file?
- Do the security notes explain the secret-handling approach?

## 16. Common Mistakes

- Hardcoding credentials in public code.
- Assuming the reviewer already knows what to keep private.

## 17. Consequences of Misuse or Misunderstanding

Poor credential discipline creates avoidable security risk and weakens professional credibility.

## 18. Mentor or Self-Review Questions

1. How did you keep credentials private?
2. What does the example file contain?
3. How can another reviewer configure the project safely?

## 19. Reflection Prompt

What did this week teach you about configuration as a professional responsibility instead of only a coding step?

## 20. Interview Explanation

> In Week 06, I separated example configuration from real private settings so the connected project could be shared safely and reproduced responsibly.

## 21. Completion Criteria

This session is complete when the configuration approach is safe and documented clearly.

## 22. Closing Mentor Note

If the repository is not safe to share, the connected system is not ready for professional review.