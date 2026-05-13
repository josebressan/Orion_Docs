# Session 01 - IoT Architecture, Local vs Remote Monitoring

## 1. Session Mission

Understand how embedded data becomes more useful when it is visible outside the local device context.

## 2. What This Concept Means

IoT systems connect sensing, processing, communication, and remote visibility.

## 3. Why This Matters

Remote monitoring changes the value of the system because the user no longer needs to sit at the device to understand its state.

## 4. Historical or Origin Context

Connected monitoring systems became more common as low-cost embedded devices gained networking capabilities.

## 5. Professional Context

IoT architecture appears in industrial monitoring, smart buildings, remote sensing, and connected products.

## 6. Core Vocabulary

- IoT
- local monitoring
- remote monitoring
- dashboard
- data flow

## 7. Beginner-Friendly Explanation

Local monitoring usually means looking at a serial terminal near the board. Remote monitoring means the information appears somewhere else.

## 8. Engineering-Level Explanation

The architecture matters because the communication path, update method, and user visibility define how useful and reliable the connected system becomes.

## 9. Core Formula, Syntax, Command, Rule, or Workflow

```text
Sensor -> Microcontroller -> Communication path -> Remote output -> User
```

## 10. Line-by-Line or Part-by-Part Explanation

`sensor` produces the measurement.

`communication path` moves the data.

`remote output` makes the state visible somewhere else.

## 11. Guided Examples

A browser page hosted by an ESP32 is one remote view.

An MQTT client receiving published data is another remote view.

## 12. Practice Ladder

### Level 1 - Easy

#### A. Concept Check

Explain the difference between local and remote monitoring.

#### B. Technical Exercise

Choose the Week 06 remote-output path.

#### C. Engineering Interpretation

Explain why remote visibility is useful.

#### D. Evidence to Save

Save the note in `README.md`.

## 13. Apply This Session to the Weekly Lab

Choose the communication path and describe the data flow before implementation begins.

## 14. Required Evidence

- `README.md`
- `diagrams/data_flow_diagram.png`

## 15. Validation Checklist

- Is the remote path explained clearly?
- Is the difference between local and remote visibility clear?

## 16. Common Mistakes

- Treating any output as if it were remote monitoring.
- Ignoring the user side of the system.

## 17. Consequences of Misuse or Misunderstanding

Weak architecture thinking makes the connected system harder to explain and reproduce.

## 18. Mentor or Self-Review Questions

1. What is the chosen remote path?
2. What makes it different from Serial Monitor output?
3. What user sees the data?

## 19. Reflection Prompt

How did your view of the system change once the user perspective became part of the design?

## 20. Interview Explanation

> In Week 06, I learned to describe the connected system as a full data path from sensor to user, not only as a microcontroller program.

## 21. Completion Criteria

This session is complete when the connected-system path is documented clearly.

## 22. Closing Mentor Note

Remote visibility is not only a feature. It changes the architecture of the project.