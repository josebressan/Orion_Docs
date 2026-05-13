# Week 03 References and Further Learning

Use these references to strengthen the concepts and tools introduced during Week 03.

Do not treat this file as a link dump. Each source should support a specific part of the weekly work.

## 1. Interface Fundamentals

### Arduino Documentation — Digital Pins

https://www.arduino.cc/en/Tutorial/DigitalPins

**Why it matters:** This reference supports the GPIO side of the project and helps explain how the controller handles simple input and output signals alongside the interface device.

**Use it for:** Supporting the Week 03 README, the status LED logic, and the design explanation in `weekly_report.md`.

### Arduino Language Reference — Serial.begin()

https://docs.arduino.cc/language-reference/en/functions/communication/serial/begin/

**Why it matters:** Week 03 still depends on UART-style serial diagnostics even though the main device may use another interface bus.

**Use it for:** Supporting startup diagnostics in `evidence/serial_diagnostics_capture.md` and explaining the bring-up path in the weekly report.

## 2. I2C and Device Communication

### Arduino Language Reference — Wire Library

https://docs.arduino.cc/language-reference/en/functions/communication/wire/

**Why it matters:** The Wire library is one of the most common entry points for I2C communication in Arduino-style projects.

**Use it for:** Supporting `code/multi_interface_embedded_controller/multi_interface_embedded_controller.ino` and the library notes in `docs/library_setup_notes.md`.

### Arduino Language Reference — Wire.begin()

https://docs.arduino.cc/language-reference/en/functions/communication/wire/begin/

**Why it matters:** This reference helps the intern understand how the I2C bus is initialized.

**Use it for:** Supporting the startup diagnostics and the initialization notes in `docs/library_setup_notes.md`.

### Arduino Language Reference — Wire.beginTransmission()

https://docs.arduino.cc/language-reference/en/functions/communication/wire/begintransmission/

**Why it matters:** This reference helps explain the logic behind checking or communicating with a specific address on the bus.

**Use it for:** Supporting device-detection reasoning in `docs/debugging_notes.md` and the weekly report explanation.

### Adafruit Learn — How to Scan and Detect I2C Addresses

https://learn.adafruit.com/scanning-i2c-addresses/arduino

**Why it matters:** This guide helps the intern understand how address detection works and why a device that is powered may still fail to appear.

**Use it for:** Supporting the failure-mode test or the Week 03 stretch challenge if an I2C scanner is used.

## 3. Bring-Up, Pin Mapping, and Documentation

### Arduino Uno Rev3 Product Information

https://store.arduino.cc/products/arduino-uno-rev3

**Why it matters:** When the board is an Arduino Uno, this reference helps confirm board-level assumptions such as voltage and default pin behavior.

**Use it for:** Supporting `docs/board_assumptions.md` and `docs/pin_map.md`.

### GitHub Docs — Basic Writing and Formatting Syntax

https://docs.github.com/en/get-started/writing-on-github/basic-writing-and-formatting-syntax

**Why it matters:** Week 03 requires readable mapping tables, diagnostics notes, and a reviewable weekly report.

**Use it for:** Improving `docs/pin_map.md`, `docs/interface_table.md`, `evidence/serial_diagnostics_capture.md`, and `weekly_report.md`.

### Pro Git Book — Recording Changes to the Repository

https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository

**Why it matters:** Week 03 requires meaningful bring-up checkpoints, not only a final upload.

**Use it for:** Writing cleaner commit history notes in `docs/git_commit_history.md` and optional setup notes in `docs/git_command_log.md`.

## 4. Reference Use Rule

Use references to support understanding, not to avoid thinking.

Every important concept still needs to be:

1. practiced
2. applied in the lab
3. validated with evidence
4. explained in the intern's own words

## Closing Mentor Note

Week 03 becomes much stronger when the intern treats interface work as a system bring-up problem rather than only a code example.

If your mapping, diagnostics, and troubleshooting make the device behavior understandable, you are moving toward real embedded engineering practice.