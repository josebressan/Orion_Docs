# Session 02 - Network Interfaces, HTTP, MQTT, and Dashboard Options

## 1. Session Mission

Learn how to compare common connected-system approaches and choose one intentionally.

## 2. What This Concept Means

Week 06 can use different communication paths, such as HTTP, MQTT, or a host-assisted dashboard.

## 3. Why This Matters

The chosen interface changes the setup complexity, tools, and explanation burden.

## 4. Historical or Origin Context

Different connected protocols became popular because different systems needed different tradeoffs in simplicity, scale, and tooling.

## 5. Professional Context

HTTP and MQTT are common in connected prototypes and real IoT systems.

## 6. Core Vocabulary

- HTTP
- MQTT
- client
- server
- broker
- dashboard

## 7. Beginner-Friendly Explanation

HTTP is often easy to see in a browser. MQTT is message-based and often used for lightweight device communication.

## 8. Engineering-Level Explanation

The right choice depends on the project goal, the tools available, and how much setup complexity the intern can support responsibly.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
List options -> Compare setup burden -> Compare visibility -> Choose one path -> Document why it fits the project
```

## 10. Line-by-Line or Part-by-Part Explanation

`HTTP` often fits simple web dashboards.

`MQTT` often fits message-oriented connected systems.

`host-assisted dashboard` may be simpler when the board itself is not hosting the interface.

## 11. Guided Examples

An ESP32 local web page is often easier for beginners.

An MQTT flow may better mirror some real IoT architectures.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain one difference between HTTP and MQTT.

#### B. Technical Exercise

Choose the Week 06 interface path.

#### C. Engineering Interpretation

Explain why that choice fits the current week better than one alternative.

#### D. Evidence to Save

Save the note in `README.md`.

## 13. Apply This Session to the Weekly Lab

Document the selected network or communication path before implementation begins.

## 14. Required Evidence

- `README.md`
- `docs/setup_instructions.md`

## 15. Validation Checklist

- Is the chosen approach documented?
- Is one alternative acknowledged?

## 16. Common Mistakes

- Choosing a path only because a random example exists.
- Ignoring the setup complexity.

## 17. Consequences of Misuse or Misunderstanding

Poor interface selection leads to harder setup, weaker explanation, and more confusion during review.

## 18. Mentor or Self-Review Questions

1. Why did you choose this connected path?
2. What alternative did you not use?
3. What tradeoff mattered most?

## 19. Reflection Prompt

What did you learn once you compared the communication options instead of treating them as interchangeable?

## 20. Interview Explanation

> In Week 06, I chose a connected-system path intentionally by comparing visibility, tooling, and setup burden rather than copying the first example I found.

## 21. Completion Criteria

This session is complete when the chosen communication path and its main tradeoff are documented clearly.

## 22. Closing Mentor Note

A better architecture choice often saves more time than a faster coding start.