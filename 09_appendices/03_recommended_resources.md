# Recommended Learning Resources

## Purpose

This appendix helps the intern choose resources deliberately instead of wandering through random tutorials.

The goal is not to read everything.

The goal is to choose the right resource for the current week, use it to unblock a real task, and then return to the ORION workflow.

## How to Use This Guide

Use these rules every time you look for outside help:

1. Start with the ORION document for the current week.
2. Use one primary external resource for the specific concept you need.
3. Build, test, or document something immediately after reading.
4. Stop when you can explain the concept and apply it.
5. Record the useful resource in your weekly report or notebook if it materially helped.

## Resource Selection Rules

Choose resources that are:

- directly relevant to the current week
- beginner-friendly but technically honest
- specific enough to solve the task in front of you
- consistent with low-voltage, safe home-lab work

Avoid:

- opening five tutorials at once
- copying code without understanding it
- jumping to advanced material before completing the baseline task
- treating a YouTube video as proof that you understand the concept

## Week-Aware Resource Guide

| Resource | Weeks | Use It For | What to Learn From It | Stop When You Can... | Avoid Using It For |
|---|---|---|---|---|---|
| Arduino official documentation | 1-6 | Basic syntax, board behavior, digital I/O, serial work | Correct function usage and official examples | explain what the code does without copying it line-by-line | replacing the ORION assignment workflow |
| ESP32 documentation | 3-10 | ESP32 board setup, pin behavior, Wi-Fi basics | board-specific capabilities and limits | explain why ESP32 differs from Arduino Uno in your project | reading everything before you build |
| PlatformIO documentation | 2-10 | Professional embedded workflow and project structure | project organization, build/upload process | create and explain a working project structure | using advanced features before basic firmware works |
| Adafruit Learning System | 1-10 | Clear beginner-friendly sensor and wiring tutorials | practical setup, library use, wiring discipline | reproduce the concept in your own build and document it | hopping across unrelated modules |
| SparkFun tutorials | 1-10 | Sensor bring-up, circuit explanations, wiring checks | stepwise hardware explanations and troubleshooting hints | wire the circuit correctly and explain the signal path | treating it as a substitute for your notebook |
| All About Circuits | 1-5 | Electrical fundamentals and circuit reasoning | voltage, current, resistance, power, measurement logic | explain the circuit in your own words and solve one problem without help | skimming theory without doing a calculation |
| Khan Academy electrical engineering basics | 1-2 | Refreshing weak fundamentals quickly | concept refresher for voltage, current, and resistance | explain the concept and apply it to Week 1 | using it instead of the ORION sessions |
| Practical Electronics for Inventors | 1-10 | Deeper component behavior and circuit understanding | professional-level intuition about parts and design choices | connect the reading to a real design decision in your notebook | trying to cover full chapters without a project need |
| Python official tutorial | 2-6 | Beginner Python syntax and small scripts | loops, files, functions, and basic structure | write and explain a small script used in your project | learning advanced Python libraries too early |
| Real Python | 2-6 | Practical beginner coding examples | readable examples for scripts and data handling | adapt one useful pattern to your own project | collecting articles without building |
| Matplotlib documentation | 4-6 | Basic charts for logged data | plotting syntax and formatting | produce one readable chart from your own data | advanced customization before basic plotting works |
| GitHub Skills | 2-10 | GitHub workflow basics | repository, commit, branch, and collaboration habits | create a clean, reviewable repository and explain your commit logic | replacing your own commit history notes |
| Markdown Guide | 1-10 | Markdown formatting and document structure | headings, tables, lists, code blocks, links | produce a clear README or report section | polishing formatting before content is technically correct |
| diagrams.net documentation | 3-10 | Block diagrams and simple architecture visuals | how to create clean diagrams quickly | make one diagram that another person can understand | spending too long on visual styling |
| Introductory PID/control tutorials | 5-8 | High-level control concepts only | basic control vocabulary and why feedback matters | explain open-loop vs. closed-loop control clearly | implementing full PID before basic control logic works |
| Arduino motor control tutorials | 5-8 | Safe starter examples for motor drivers and servos | wiring discipline and actuator control patterns | demonstrate one working control behavior and document it | copying complete robot projects blindly |
| Basic robotics sensor integration tutorials | 6-10 | Combining sensors, motors, and logic | integration ideas and failure patterns | explain how data from a sensor changes system behavior | expanding capstone scope beyond what you can finish |

## Best Resource by Program Need

### If the intern needs electrical fundamentals

Start with:

1. All About Circuits
2. Khan Academy electrical engineering basics
3. Practical Electronics for Inventors for deeper follow-up

### If the intern needs embedded bring-up help

Start with:

1. Arduino documentation or ESP32 documentation
2. Adafruit Learning System or SparkFun tutorial matching the exact component

### If the intern needs documentation or portfolio help

Start with:

1. Markdown Guide
2. GitHub Skills
3. diagrams.net documentation

### If the intern needs Python or data handling help

Start with:

1. Python official tutorial
2. Real Python
3. Matplotlib documentation only after the data is already collected

## Resource Logging Guidance

If an external resource materially influenced the build, log it in one of these places:

- engineering notebook
- weekly report
- references section of the project README

Use this short format:

```text
Resource used:
Why it was used:
What it helped solve:
What was learned:
```

## Closing Mentor Note

Strong interns do not prove seriousness by collecting many tutorials.

They prove seriousness by selecting one useful resource, learning the needed concept, applying it to the project, and documenting what changed because of that learning.
