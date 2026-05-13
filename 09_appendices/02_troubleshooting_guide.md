# Troubleshooting Guide

## Purpose

This guide helps the intern troubleshoot like an engineer instead of changing random things and hoping the problem disappears.

The goal is not to avoid failure.

The goal is to investigate failure in a structured way, learn from it, and document the reasoning clearly.

## Core Rule

Do not guess randomly.

Change one thing at a time and record the result.

## Standard Troubleshooting Workflow

Use this sequence every time:

```text
Problem → Observation → Hypothesis → Test → Result → Fix → Lesson Learned
```

### What each step means

| Step | What it means |
|---|---|
| Problem | State the failure clearly. |
| Observation | Record what is actually true right now. |
| Hypothesis | Name one likely cause. |
| Test | Choose one action that can confirm or reject that cause. |
| Result | Record exactly what happened. |
| Fix | Apply the corrective action supported by the evidence. |
| Lesson Learned | Record what should be checked earlier next time. |

## Fast Triage Order

When the problem is unclear, start here:

1. verify power
2. verify ground
3. verify wiring against the diagram
4. verify pin numbers and board configuration
5. verify code upload or runtime behavior
6. verify measurements instead of relying only on visual behavior

## Worked Example 1 — LED Does Not Turn On

| Step | Example |
|---|---|
| Problem | LED 1 does not light even though the code uploads successfully. |
| Observation | Board powers on, serial output works, LED 2 works. |
| Hypothesis | LED 1 may be reversed or on the wrong breadboard row. |
| Test | Check LED polarity, trace the circuit path, and measure pin 8 HIGH to GND. |
| Result | Pin 8 measured correctly, but LED polarity was reversed. |
| Fix | Reverse LED orientation. |
| Lesson Learned | Verify polarity before blaming the code. |

## Worked Example 2 — Sensor Reading Looks Unstable

| Step | Example |
|---|---|
| Problem | Temperature readings jump up and down too much to trust. |
| Observation | Values change by several degrees between samples while the room is stable. |
| Hypothesis | Wiring is loose, sampling is too fast, or the sensor needs settling time. |
| Test | Reseat wires, reduce sampling frequency, and compare 10 consecutive readings. |
| Result | The values stabilize after reducing sample rate and improving wiring. |
| Fix | Keep the slower sample rate and document the sensor limitation. |
| Lesson Learned | Not every fast reading is a useful reading. |

## Worked Example 3 — Code Does Not Upload

| Step | Example |
|---|---|
| Problem | Firmware upload fails with a connection or board error. |
| Observation | The IDE cannot complete the upload and the board does not reset correctly. |
| Hypothesis | Wrong board selected, wrong port selected, or the USB cable is charge-only. |
| Test | Recheck board selection, recheck COM port, then try a known data-capable USB cable. |
| Result | Upload works after changing the cable. |
| Fix | Replace the cable and label it as data-capable. |
| Lesson Learned | A cable is not automatically suitable for programming just because it powers the board. |

## Common Issue Library

### 1. Circuit does not power on

Check:

1. Is the USB cable working and data-capable?
2. Is the board receiving power?
3. Is ground connected correctly?
4. Is the component voltage rating correct?
5. Is there a short circuit?
6. Is the correct board selected in the IDE?

### 2. LED does not turn on

Check:

1. LED polarity.
2. Resistor value.
3. Correct pin number.
4. Ground connection.
5. Firmware uploaded successfully.
6. Whether the pin is configured as output.

### 3. Button input behaves randomly

Check:

1. Whether a pull-up or pull-down resistor is present.
2. Whether the input pin is floating.
3. Whether the button is on the intended breadboard rows.
4. Whether debounce behavior is needed.

### 4. Sensor gives strange readings

Check:

1. Correct voltage.
2. Correct pins.
3. Library compatibility.
4. Sampling rate.
5. Loose wires.
6. Sensor orientation.
7. Whether calibration is needed.

### 5. Sensor gives no readings at all

Check:

1. Power and ground first.
2. Address or bus settings for I2C devices.
3. Whether the code is using the correct pins.
4. Whether the sensor is supported by the library version.

### 6. I2C device does not respond

Check:

1. SDA and SCL pin mapping.
2. Common ground.
3. Pull-up requirements if relevant.
4. I2C address scanning result.
5. Logic-level compatibility between 3.3V and 5V devices.

### 7. Serial output is unreadable

Check:

1. Baud rate in code.
2. Baud rate in the serial monitor.
3. Board reset behavior.
4. Whether the device is restarting repeatedly.

### 8. Code does not upload

Check:

1. Board selection.
2. Port selection.
3. USB cable data capability.
4. Driver installation.
5. Serial monitor closed during upload.
6. Correct boot mode for ESP32 if needed.

### 9. Wi-Fi does not connect

Check:

1. SSID spelling.
2. Password spelling.
3. 2.4 GHz network availability.
4. Signal strength.
5. Serial debug output.
6. Whether the device is restarting due to power issues.

### 10. Dashboard or logged data is missing

Check:

1. Whether data is actually being produced.
2. Whether the file path or endpoint is correct.
3. Whether the script is running in the intended folder.
4. Whether timestamps or formatting broke the parser.

### 11. Motor behaves unpredictably

Check:

1. Separate motor power if needed.
2. Common ground between controller and driver.
3. Motor driver wiring.
4. Power supply current capability.
5. Code logic.
6. Mechanical friction.

### 12. Servo jitters or chatters

Check:

1. Power stability.
2. Shared ground.
3. PWM timing or library use.
4. Mechanical load.
5. Whether the command signal is changing too often.

## When to Escalate

Pause and ask for mentor help or step away briefly when:

- the circuit becomes hot unexpectedly
- you are unsure about voltage compatibility
- repeated changes create more confusion instead of less
- you cannot explain what variable you are testing anymore

## Troubleshooting Log Template

Use a troubleshooting table like this in your notebook or project docs:

| Issue | Observation | Hypothesis | Test performed | Result | Fix | Lesson learned | Next step |
|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |

## Closing Mentor Note

Strong troubleshooting is not about being fast.

It is about being honest, structured, and clear enough that another person could understand how you moved from confusion to evidence-backed action.
