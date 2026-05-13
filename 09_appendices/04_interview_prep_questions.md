# Interview Preparation Questions

## Purpose

This appendix helps the intern turn ORION work into interview-ready answers.

The goal is not to memorize a script.

The goal is to explain real engineering work clearly, honestly, and with enough technical detail that another person can trust the answer.

## How to Use This Guide

For each category below:

1. choose one real ORION project or week
2. answer out loud in 60 to 120 seconds
3. reduce vague words like “stuff,” “things,” or “it worked”
4. add one concrete technical detail, one validation detail, and one lesson learned

## Answer Length Guidance

| Situation | Recommended Length |
|---|---|
| Quick recruiter screen | 30-60 seconds |
| Technical interview answer | 60-120 seconds |
| Deep project walkthrough | 2-4 minutes with follow-up questions |

## Strong Answer Checklist

A strong answer usually includes:

- the project or problem context
- what you personally built, changed, or tested
- one or two concrete technical details
- how you validated the result
- what went wrong or what was difficult
- what you learned or would improve next

## Technical Project Questions

1. What was your most complete ORION project?
2. What problem did it solve?
3. What hardware did you use?
4. What firmware or software did you write?
5. What sensors or inputs were involved?
6. What outputs or actions did the system produce?
7. How did you test it?
8. What failed during the build?
9. How did you troubleshoot the failure?
10. What would you improve in a second version?

## Electrical Engineering Questions

1. How did you apply Ohm's Law in your project?
2. How did you choose resistor values?
3. How did you verify voltage or continuity?
4. What power considerations did you have?
5. What sensor limitations did you observe?

## Embedded Systems Questions

1. What is the difference between analog and digital input?
2. What is PWM and how did you use it?
3. What is I2C and why is it useful?
4. How did your firmware make decisions?
5. How did you debug the microcontroller?

## Behavioral Questions

1. Tell me about a time your project did not work.
2. How did you organize your work?
3. How did you document your progress?
4. What did you learn independently?
5. What was your biggest improvement during the program?

## STAR Response Template

Use the STAR method when the interviewer asks for an example story:

- **Situation:** What was happening?
- **Task:** What needed to be done?
- **Action:** What did you do?
- **Result:** What happened and what did you learn?

## Worked Answer Example 1 — Technical Project

### Question

What was your most complete ORION project?

### Weak answer

> I built a sensor system with an ESP32. It used some sensors and I tested it. It taught me a lot about embedded systems.

### Why it is weak

- too vague
- no clear problem
- no evidence or validation detail
- sounds generic and forgettable

### Strong answer

> My most complete ORION project was a microcontroller-based environmental monitoring system using an ESP32, a BME280 sensor, and an OLED display. The goal was to read environmental data, display the latest values locally, and prepare the data for logging. I wrote the firmware to sample the sensor, format the readings, and update the display on a timed interval. I validated the system with repeated measurements, wiring checks, and a test log covering normal operation and sensor read failures. One of the useful lessons was that stable data required a reasonable sampling interval and clear documentation of sensor limitations.

## Worked Answer Example 2 — Electrical Reasoning

### Question

How did you apply Ohm's Law in your project?

### Weak answer

> I used Ohm's Law to calculate the resistor and then used a common resistor value.

### Why it is weak

- does not explain the variables used
- does not show whether the speaker understands the design logic
- misses the safety or validation angle

### Strong answer

> In Week 1, I used Ohm's Law to choose a current-limiting resistor for an LED connected to a microcontroller output. I estimated the supply at 5 volts, used an LED forward voltage of about 2 volts, and selected a target current near 10 milliamps. That gave a calculated resistance near 300 ohms, so I chose a 330-ohm resistor as a safer common value. I documented the calculation, then confirmed the circuit behavior with voltage measurements and observed brightness. That let me explain the resistor choice as a design decision rather than saying I picked it because it was available.

## Worked Answer Example 3 — Troubleshooting

### Question

Tell me about a time your project did not work.

### Weak answer

> My circuit didn't work at first, but I fixed it.

### Why it is weak

- no actual problem statement
- no reasoning process
- no evidence of engineering behavior

### Strong answer

> In one ORION build, an LED output did not turn on even though the firmware uploaded correctly. Instead of changing multiple things at once, I wrote the problem clearly, checked the power and ground path, and measured the output pin relative to ground. That told me the pin was behaving correctly, so I shifted my hypothesis to a wiring issue. I found that the LED polarity was reversed on the breadboard. After correcting the orientation, the circuit worked as expected. The important lesson was that a working pin does not prove the whole circuit is correct, and that troubleshooting is much faster when the observations and test steps are documented.

## Worked Answer Example 4 — Career Connection

### Question

Why does this ORION experience matter for your engineering development?

### Weak answer

> It helped me learn more about electronics and programming.

### Why it is weak

- true but too broad
- does not show internship readiness
- does not connect to work habits or deliverables

### Strong answer

> ORION mattered because it forced me to do more than make a prototype function. I had to calculate component choices, build the circuit, test it, troubleshoot problems, document the results, and explain the work in a structured way. That is closer to internship work than a normal short tutorial because the output included not just code, but also measurements, reports, diagrams, and review-ready evidence. It improved both my technical confidence and my ability to communicate engineering work professionally.

## Final Practice Rule

If an answer sounds polished but could apply to anyone, it is still too generic.

Add one real project detail, one real test or measurement, and one real lesson learned.
