# ORION 10-Week Curriculum

## 1. Curriculum Purpose

This curriculum defines the 10-week technical progression for the ORION Engineering Internship Program.

It is not only a schedule. It is a structured progression that helps the intern move from foundations, to applied builds, to integration, to final capstone presentation.

The curriculum is designed to help the intern build technical confidence while also producing reviewable engineering evidence.

## 2. How to Use This Curriculum

This document provides the high-level map for the program.

Each week should convert into a work package with:

1. a clear technical focus
2. one or more applied build tasks
3. evidence and validation expectations
4. written documentation
5. mentor review discussion
6. a weekly report or equivalent summary artifact

The curriculum should be read together with the program overview, weekly assignments, session files, labs, templates, and rubrics.

## 3. Phase Structure

The curriculum is organized into five phases:

| Phase | Weeks | Focus | Primary Outcome |
|---|---|---|---|
| Phase 1 | Weeks 1–2 | Foundations and engineering workflow | Build basic technical confidence and documentation discipline |
| Phase 2 | Weeks 3–4 | Embedded systems and sensors | Connect hardware, firmware, and measurement practices |
| Phase 3 | Weeks 5–6 | Automation, control, and communication | Build responsive and connected systems |
| Phase 4 | Weeks 7–8 | Documentation, integration, and reliability | Strengthen communication and system-level thinking |
| Phase 5 | Weeks 9–10 | Capstone build and final presentation | Deliver and explain a complete technical project |

## 4. Weekly Operating Standard

Every week should follow this operating pattern:

```text
Learn → Practice → Build → Test → Troubleshoot → Document → Review → Improve
```

Every week should leave behind:

1. technical work product
2. evidence of testing or measurement
3. documentation of the build or design
4. troubleshooting notes when problems occur
5. a mentor-review-ready explanation of the work

## 5. Week-by-Week Curriculum Map

## Week 1 — Electrical and Embedded Foundations

### Purpose

Week 1 establishes the technical baseline. The intern refreshes core electrical concepts and immediately applies them with simple circuits and microcontroller experiments.

### Learning outcomes

By the end of Week 1, the intern should be able to:

- explain voltage, current, resistance, and power in practical terms
- use Ohm's Law to calculate resistor values and expected current
- build simple breadboard circuits safely
- use a multimeter to measure DC voltage, test continuity, and compare readings against expected values
- upload basic firmware to a microcontroller
- control LEDs and read digital inputs
- explain the difference between analog and digital signals

### Technical focus

- voltage, current, resistance, and power
- Ohm's Law
- pull-up and pull-down resistors
- digital input and output
- basic serial monitor usage
- breadboard wiring discipline
- safety basics for low-voltage electronics

### Applied work

1. LED current-limiting resistor calculation and test
2. button input circuit with pull-down resistor
3. LED blink with adjustable timing
4. serial monitor output for button state
5. multimeter verification of expected values

### Required evidence and deliverables

- Week 1 engineering notebook
- photos of working circuits
- code repository with at least two examples
- written explanation of Ohm's Law applied to the LED circuit
- weekly report

### Career relevance

This week builds confidence with the physical side of engineering and teaches that even simple circuits require measurement, reasoning, and verification.

## Week 2 — Programming and Engineering Workflow

### Purpose

Week 2 introduces the workflow habits that make technical work professional: GitHub, file organization, code comments, documentation, issue tracking, and repeatable testing.

### Learning outcomes

By the end of Week 2, the intern should be able to:

- organize an engineering project repository
- use GitHub for version control
- write a useful README file
- comment code clearly
- create a simple test log
- use Python for basic data handling
- explain the difference between firmware, software, and documentation

### Technical focus

- Git and GitHub basics
- repository structure
- Markdown documentation
- Arduino C/C++ basics
- Python basics for engineering data
- serial data capture
- debugging habits

### Applied work

1. create the ORION GitHub workspace
2. create a reusable project README template
3. write a simple firmware project that prints sensor-like values
4. capture serial output into a text or CSV file
5. use Python to read and summarize the data

### Required evidence and deliverables

- GitHub repository structure
- README for the Week 2 project
- simple Python script
- weekly engineering report
- short reflection on what makes a project portfolio professional

### Career relevance

Employers value interns who can show clean technical work. A strong GitHub portfolio demonstrates initiative, organization, and communication ability.

## Week 3 — Microcontrollers and Interfaces

### Purpose

Week 3 moves deeper into embedded systems. The intern learns how a microcontroller communicates with external components and how timing affects system behavior.

### Learning outcomes

By the end of Week 3, the intern should be able to:

- explain GPIO, ADC, PWM, UART, I2C, and SPI at a high level
- read analog sensor values
- generate PWM output
- use a common sensor library responsibly
- explain what a hardware interface is
- build a small embedded monitoring system

### Technical focus

- GPIO
- ADC
- PWM
- UART serial communication
- I2C sensor communication
- sensor calibration basics
- timing and sampling rate

### Applied work

1. analog input using a potentiometer or light sensor
2. PWM LED brightness control
3. I2C temperature and humidity sensor reading
4. serial output of structured sensor readings
5. basic threshold alert logic

### Required evidence and deliverables

- smart sensor station prototype
- wiring diagram
- firmware source code
- test log with at least five test cases
- weekly report

### Career relevance

Embedded systems work requires comfort connecting hardware and software. This week gives the intern language and experience that can be discussed in internship interviews.

## Week 4 — Sensors and Data Acquisition

### Purpose

Week 4 teaches the intern how engineering systems observe the physical world. The focus is not just connecting sensors, but also thinking critically about data quality, noise, calibration, and reliability.

### Learning outcomes

By the end of Week 4, the intern should be able to:

- connect and read multiple sensors
- explain measurement uncertainty and sensor limitations
- log sensor data over time
- identify noisy readings and simple filtering techniques
- compare expected and actual measurements
- document a data acquisition system

### Technical focus

- temperature and humidity sensing
- distance sensing
- motion and acceleration sensing
- sampling intervals
- noise and smoothing
- data logging
- basic visualization

### Applied work

1. build a multi-sensor environmental monitor
2. log readings to serial output
3. capture data with Python
4. create a simple chart from collected data
5. identify sensor behavior and limitations

### Required evidence and deliverables

- multi-sensor monitoring prototype
- CSV dataset generated by the system
- basic visualization
- sensor limitations section in the report
- weekly demo

### Career relevance

Engineering decisions depend on measurements. This week helps the intern learn that data acquisition is not just reading a sensor; it is designing a measurement process.

## Week 5 — Automation and Control

### Purpose

Week 5 introduces output devices and control logic. The intern begins building systems that respond to conditions rather than simply measuring them.

### Learning outcomes

By the end of Week 5, the intern should be able to:

- control LEDs, buzzers, relays, servos, or motors
- write condition-based automation logic
- explain open-loop and closed-loop control
- describe basic PID concepts at a high level
- build a simple automated response system
- identify safety considerations for actuators

### Technical focus

- actuators
- relays and switching
- servo control
- DC motor basics
- open-loop control
- closed-loop control
- basic PID vocabulary
- safety when controlling loads

### Applied work

1. servo controlled by sensor reading
2. threshold-triggered alert system
3. relay-controlled low-voltage load
4. simple feedback behavior
5. failure-mode discussion

### Required evidence and deliverables

- automation prototype
- control logic diagram
- safety notes
- test cases for normal and edge conditions
- weekly report

### Career relevance

Many real engineering systems monitor inputs and control outputs. This week introduces practical automation thinking used in robotics, industrial systems, smart devices, and control engineering.

## Week 6 — Connectivity and IoT Basics

### Purpose

Week 6 adds communication. The system becomes more useful when data can be transmitted, displayed, or monitored remotely.

### Learning outcomes

By the end of Week 6, the intern should be able to:

- explain the purpose of Wi-Fi, MQTT, REST APIs, and dashboards at a high level
- send sensor data from a device to a local computer or web endpoint
- create a simple dashboard or status page
- understand basic network reliability issues
- document a connected device architecture

### Technical focus

- Wi-Fi enabled microcontrollers
- MQTT concept overview
- REST API concept overview
- local dashboards
- JSON data structure
- basic cybersecurity awareness for connected devices

### Applied work

1. connect ESP32 to Wi-Fi
2. send sensor readings to a local endpoint or dashboard
3. display latest values in a browser or Python dashboard
4. add alert status indicators
5. document the device-to-dashboard data flow

### Required evidence and deliverables

- connected sensor prototype
- architecture diagram
- data format example
- dashboard screenshot
- weekly report

### Career relevance

Modern electrical engineers increasingly work with connected systems. Even basic familiarity with data transmission and dashboards can make an intern more versatile.

## Week 7 — Engineering Documentation and Design Review

### Purpose

Week 7 slows the rush to build and strengthens professional communication. The intern reviews previous projects, improves documentation, and learns how to conduct a design review.

### Learning outcomes

By the end of Week 7, the intern should be able to:

- create a system architecture diagram
- write clear requirements
- explain design trade-offs
- produce a structured technical report
- prepare a short engineering review presentation
- improve an existing project based on feedback

### Technical focus

- requirements writing
- architecture diagrams
- interface descriptions
- test evidence
- known limitations
- design review discipline

### Applied work

1. choose the strongest prior project
2. rewrite its README professionally
3. add diagrams and test evidence
4. conduct a mentor design review
5. identify the top two realistic capstone directions

### Required evidence and deliverables

- improved project documentation
- design review slide deck outline
- capstone shortlist with top two options and selection rationale
- updated GitHub portfolio
- weekly report

### Career relevance

Strong communication separates good academic work from strong internship evidence. This week helps turn technical work into career-ready proof.

## Week 8 — System Integration and Reliability

### Purpose

Week 8 teaches the intern to combine hardware, firmware, data, and documentation into a more complete system. The focus is integration, robustness, and troubleshooting.

### Learning outcomes

By the end of Week 8, the intern should be able to:

- integrate multiple components into one system
- identify and resolve interface issues
- create a basic reliability checklist
- run repeated tests
- document bugs and fixes
- prepare for capstone execution

### Technical focus

- integration testing
- interface failures
- power stability
- wiring reliability
- error handling
- test repeatability
- basic risk register

### Applied work

1. combine at least two previous subsystems
2. run repeated operation tests
3. document failures
4. improve wiring and code organization
5. finalize capstone project selection and backup path

### Required evidence and deliverables

- integrated prototype
- reliability test log
- bug and fix register
- final capstone plan
- weekly report

### Career relevance

Real engineering problems often appear during integration. This week develops the intern's ability to troubleshoot systems rather than isolated assignments.

## Week 9 — Capstone Build

### Purpose

Week 9 is the main capstone build week. The intern implements the selected project with a focus on functionality, evidence, and readiness for final presentation.

### Learning outcomes

By the end of Week 9, the intern should be able to:

- build a functional integrated prototype
- track progress against requirements
- test core functions
- record demonstration evidence
- prepare technical documentation
- identify remaining limitations honestly

### Technical focus

- capstone implementation
- requirements validation
- test evidence
- demo preparation
- technical storytelling

### Applied work

1. build the capstone core system
2. run functional tests
3. capture photos and videos
4. write capstone documentation
5. draft final presentation

### Required evidence and deliverables

- functional capstone prototype
- test plan and results
- draft final report
- demo evidence
- presentation draft

### Career relevance

This week creates the strongest portfolio artifact. A working capstone with clear documentation is valuable for internship applications and interviews.

## Week 10 — Final Engineering Review

### Purpose

Week 10 converts the capstone into a professional final deliverable. The intern presents the project as an engineer, not only as someone who completed an assignment.

### Learning outcomes

By the end of Week 10, the intern should be able to:

- present a technical system clearly
- explain design decisions and trade-offs
- demonstrate the working prototype
- discuss test results and limitations
- answer technical questions
- translate the experience into resume and interview language

### Technical focus

- final presentation
- engineering review format
- portfolio polish
- resume bullets
- interview preparation

### Applied work

1. finalize the capstone README
2. finalize the engineering report
3. record or perform the final demo
4. conduct the final mentor review
5. update resume and LinkedIn language

### Required evidence and deliverables

- final capstone report
- final presentation
- demo video or photos
- updated GitHub portfolio
- resume bullets
- completion checklist

### Career relevance

The final review gives the intern practice communicating technical work clearly, which is essential for interviews, research discussions, and engineering career growth.

## 6. Curriculum Completion Standard

The curriculum should be considered complete only when the intern has:

1. built and documented the weekly work
2. captured reviewable evidence across the program
3. demonstrated progressively stronger engineering reasoning
4. completed a capstone project with validation and presentation materials
5. translated the work into portfolio, resume, and interview-ready language
