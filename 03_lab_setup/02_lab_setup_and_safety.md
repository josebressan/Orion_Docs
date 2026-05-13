# Lab Setup and Safety Guide

## Purpose

A good lab setup helps the student work more safely, stay organized, and build professional habits. Even a home workspace can be operated like a small engineering lab.

The goal is not to create a perfect laboratory.

The goal is to create a repeatable, low-voltage, reviewable workspace where the intern can build, measure, troubleshoot, and document work reliably.

## Workspace requirements

The student should have:

- A clear desk or table.
- Good lighting.
- Access to a computer.
- A safe place to store electronics.
- Small containers for components.
- A notebook or digital engineering journal.
- Basic tools within reach.

## Organization system

Recommended bins or labeled bags:

- Microcontrollers.
- Sensors.
- Resistors and passive components.
- Motors and actuators.
- Wires and connectors.
- Tools.
- Current project parts.
- Completed project parts.

## Safety rules

1. Do not work with mains AC voltage.
2. Do not connect unknown power sources to a circuit.
3. Check polarity before powering a circuit.
4. Disconnect power before changing wiring.
5. Use current-limiting resistors with LEDs.
6. Avoid short circuits by keeping wires organized.
7. Do not leave powered circuits unattended.
8. Use eye protection when soldering or cutting wires.
9. Keep drinks away from the electronics workspace.
10. Document unsafe or uncertain conditions before continuing.

### How to check polarity before powering

Use this quick method:

1. identify the positive and ground pins on the board
2. identify LED anode and cathode or any sensor power markings
3. compare the wiring against the diagram or intended circuit path
4. if uncertain, pause and trace the path before applying power

## Power discipline

Before powering any circuit, the student should ask:

- What voltage does each component require?
- What is the expected current draw?
- Are ground connections correct?
- Are power and signal pins clearly identified?
- Is there any chance of a short circuit?

### How to answer the power-discipline questions

| Question | How to answer it in practice |
|---|---|
| What voltage does each component require? | Check the module label, datasheet, or the kit documentation before wiring. |
| What is the expected current draw? | Start with a reasonable estimate from the datasheet or tutorial and write it down in the notebook. |
| Are ground connections correct? | Confirm every subsystem that must share a reference is tied to the same ground path. |
| Are power and signal pins clearly identified? | Point to each one physically or mark it on the diagram before powering. |
| Is there any chance of a short circuit? | Look for adjacent pins bridged by a wire, reversed power rails, or exposed leads touching. |

### Worked example — Week 1 LED circuit

| Check | Example answer |
|---|---|
| Voltage requirement | Arduino output is about 5V. LED uses about 2V. |
| Expected current draw | Target current is about 10mA through the LED branch. |
| Ground path | LED cathode returns to GND through the intended path. |
| Power and signal identification | Pin 8 is the signal source, resistor is in series, LED polarity is confirmed. |
| Short-circuit risk | No loose wires across the power rails and resistor is present. |

This example is simple, but it demonstrates the right habit: ask the questions before the failure, not only after it.

## Debugging discipline

When something does not work:

1. Stop changing multiple things at once.
2. Verify power.
3. Verify ground.
4. Verify wiring against the diagram.
5. Test one component at a time.
6. Add serial print statements or simple indicators.
7. Record what was changed.
8. Repeat the test.

### Worked debugging example

Problem: LED does not blink even though the code uploaded.

1. verify power to the board
2. verify the correct pin is used in code and wiring
3. verify resistor and LED polarity
4. measure the output pin relative to ground
5. record the result before changing anything else

If the pin behaves correctly but the LED still stays off, the likely issue is in the circuit path rather than the firmware.

## Engineering notebook discipline

Every session should include:

- Date.
- Objective.
- Components used.
- Steps performed.
- Measurements or observations.
- Issues found.
- Fixes attempted.
- Final status.
- Next action.

The notebook can be digital, but it should be consistent and easy to review.

## Minimum Pre-Power Checklist

Before turning power on, confirm all of the following:

- [ ] Board type is known and supported by the intended code.
- [ ] Power source is low-voltage and appropriate for the board.
- [ ] Signal pins and power pins are not confused.
- [ ] All grounds that need to be common are actually connected.
- [ ] LED and sensor polarity have been checked.
- [ ] A resistor is in series where required.
- [ ] The wiring has been compared against a sketch, diagram, or intended path description.

## Closing Mentor Note

Safety discipline is not separate from engineering discipline.

A careful pre-power check, a clear notebook entry, and a controlled troubleshooting workflow are part of professional technical work, even in a home lab.
