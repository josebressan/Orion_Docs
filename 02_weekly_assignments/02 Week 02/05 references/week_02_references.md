# Week 02 References and Further Learning

Use these references to strengthen the concepts and tools introduced during Week 02.

Do not treat this file as a link dump. Each source should support a specific part of the weekly work.

## 1. Serial Communication

### Arduino Language Reference — Serial.begin()

https://docs.arduino.cc/language-reference/en/functions/communication/serial/begin/

**Why it matters:** This source explains how serial communication is initialized and why baud rate is part of the system setup.

**Use it for:** Verifying the startup code and explaining the baud rate choice in the README or weekly report.

### Arduino Language Reference — Serial.print()

https://docs.arduino.cc/language-reference/en/functions/communication/serial/print/

**Why it matters:** This source shows how to print readable serial messages and combine labels with live values.

**Use it for:** Improving the structure of the status line and understanding the difference between `print` and `println`.

## 2. Analog and Digital Input

### Arduino Language Reference — analogRead()

https://docs.arduino.cc/language-reference/en/functions/analog-io/analogread/

**Why it matters:** This source explains how analog input is read and what kind of value the ADC returns.

**Use it for:** Supporting the ADC interpretation notes and the voltage estimate discussion.

### Arduino Documentation — Digital Pins

https://www.arduino.cc/en/Tutorial/DigitalPins

**Why it matters:** This source clarifies how digital inputs behave and how pins can be configured for input use.

**Use it for:** Reviewing button logic, stable signal definitions, and pin behavior.

### Arduino Language Reference — pinMode()

https://docs.arduino.cc/language-reference/en/functions/digital-io/pinmode/

**Why it matters:** This source explains input and output pin modes, including why `INPUT_PULLUP` changes the logic interpretation.

**Use it for:** Documenting the selected button wiring strategy.

## 3. Code Quality and Workflow

### Arduino Language Reference — Functions

https://docs.arduino.cc/learn/programming/functions/

**Why it matters:** This source supports the idea that repeated or unclear logic should be organized into reusable functions.

**Use it for:** Planning `estimateVoltage()`, `classifyAnalogValue()`, `isButtonPressed()`, or similar helpers.

### Pro Git Book — Recording Changes to the Repository

https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository

**Why it matters:** Week 02 requires meaningful commits, not only a final upload.

**Use it for:** Writing cleaner commit history notes and understanding why incremental changes matter.

### GitHub Docs — Basic Writing and Formatting Syntax

https://docs.github.com/en/get-started/writing-on-github/basic-writing-and-formatting-syntax

**Why it matters:** Week 02 depends on readable evidence files, serial capture notes, and a reviewable weekly report.

**Use it for:** Improving `README.md`, `evidence/serial_monitor_output_capture.md`, and `weekly_report.md` so another reviewer can follow the project quickly.

### Arduino Language Reference — if

https://docs.arduino.cc/language-reference/en/structure/control-structure/if/

**Why it matters:** The LOW, NORMAL, and HIGH classification logic depends on conditional decision-making that should be clear and correct.

**Use it for:** Supporting `code/serial_sensor_console/serial_sensor_console.ino` and explaining threshold logic in `docs/adc_voltage_notes.md`.

## 4. Documentation and Review Quality

References also support the reviewability of the work, not only the technical behavior.

Use them to strengthen:

- code readability
- serial output clarity
- evidence formatting
- weekly report quality

## 5. Reference Use Rule

Use references to support understanding, not to avoid thinking.

Every important concept still needs to be:

1. practiced
2. applied in the lab
3. validated with evidence
4. explained in the intern's own words

## Closing Mentor Note

This week is about making program behavior visible.

If the system feels easier to understand because of your labels, functions, serial logs, and debugging notes, then you are moving in the right direction.