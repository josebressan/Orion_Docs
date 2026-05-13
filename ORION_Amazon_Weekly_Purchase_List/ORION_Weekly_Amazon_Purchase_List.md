# ORION Engineering Labs — Weekly Amazon Purchase List
## Summer 2026 Engineering Internship Program

This purchasing guide is designed for a junior Electrical Engineering student completing a 10-week home-based engineering internship. The goal is not to buy random hobby parts. The goal is to purchase hardware in a sequence that supports a logical progression: electrical fundamentals → embedded systems → sensors → automation → IoT → integration → capstone demonstration.

**Important safety boundary:** This program should remain in the low-voltage DC range. Do **not** work with household AC mains voltage, wall outlets, breaker panels, or exposed high-current systems. Any soldering, battery work, or mechanical cutting should be done with supervision and safety glasses.

## Buying Strategy

- **Buy Pre-Program / Week 0 and Week 1 items before the program starts.** These items are used immediately.
- **Buy Weeks 2–4 before Week 2 starts** if shipping may be slow.
- **Buy Weeks 5–8 only after he confirms he is engaged and progressing.** This avoids overbuying.
- **Buy Week 9 optional items only after choosing the capstone direction.**
- Use the Amazon search phrases provided instead of relying on a single exact listing, because availability, price, and sellers change frequently.

## Product Selection Rules

When shopping on Amazon, prefer products that have:

1. Clear compatibility with Arduino, ESP32, or Raspberry Pi.
2. Documentation, tutorials, or a downloadable PDF/manual.
3. Many recent reviews and a rating around 4.3+ when possible.
4. Prime shipping or reliable delivery timing.
5. Clear pictures of the exact included parts.
6. Low-voltage DC operation.

Avoid:

- No-name kits with no documentation.
- AC mains measurement kits.
- High-current batteries without protection circuits.
- Robotics kits that are too complex before he learns sensors and motor drivers.


---

# Pre-Program / Week 0

Purpose: establish the home lab foundation before the internship begins. These items support safe prototyping, basic measurement, and the first embedded labs.

| Priority | Product | Qty | Amazon Search Phrase | Why It Matters | Used In | Selection Notes | Estimated Cost |
|---|---:|---:|---|---|---|---|---:|
| Required | ESP32 Development Board Starter Kit with sensors and breadboard | 1 | `ESP32 starter kit sensors breadboard jumper wires Amazon` | Primary microcontroller platform for embedded and IoT labs | Weeks 1-10 | Prefer USB-C ESP32 DevKit, included breadboard, LEDs, resistors, jumpers, basic sensors. Avoid kits without documentation. | $25-$60 |
| Required | Digital Multimeter | 1 | `digital multimeter auto ranging electronics Amazon` | Measure voltage, resistance, continuity, and basic current safely | Weeks 1-10 | Auto-ranging, continuity beep, fused current input. CAT rating is helpful but this program stays low voltage. | $20-$45 |
| Required | Breadboard + Jumper Wire Assortment | 1 | `solderless breadboard jumper wires kit Amazon` | Build reusable circuits without soldering | Weeks 1-10 | Buy extra even if the starter kit includes some; students run out of jumpers quickly. | $10-$20 |
| Required | Resistor, LED, capacitor, potentiometer electronics component kit | 1 | `electronics components kit resistors LEDs capacitors potentiometers Amazon` | Core components for circuit fundamentals, voltage dividers, signal conditioning | Weeks 1-4 | Look for labeled resistor values and common capacitors. A compartment box is useful. | $10-$25 |
| Required | Safety glasses | 1 | `anti fog safety glasses clear Amazon` | Basic lab safety for soldering, cutting wires, and handling components | Weeks 1-10 | Clear lenses, comfortable enough to wear during lab work. | $7-$15 |
| Recommended | Helping hands / PCB holder | 1 | `helping hands soldering electronics holder Amazon` | Hold wires, sensors, and boards during assembly and testing | Weeks 2-10 | Helpful even without soldering because it stabilizes small parts. | $10-$25 |
| Recommended | Small electronics storage organizer | 1 | `electronics component storage organizer small parts Amazon` | Keep parts organized by week/project and reduce lost components | Weeks 1-10 | Choose adjustable dividers and labels. | $10-$25 |

---

# Week 1

Purpose: begin with simple circuits and microcontroller basics. The student should focus on confidence, not complexity.

| Priority | Product | Qty | Amazon Search Phrase | Why It Matters | Used In | Selection Notes | Estimated Cost |
|---|---:|---:|---|---|---|---|---:|
| Required | Arduino Uno R3 compatible board or Arduino starter kit | 1 | `Arduino Uno R3 starter kit Amazon` | Beginner-friendly board for basic electrical/embedded refresh before ESP32 complexity | Weeks 1-3 | Can be skipped if the ESP32 kit is strong and he already knows Arduino basics, but Arduino is useful for simple labs. | $20-$60 |
| Required | USB data cables pack compatible with ESP32/Arduino | 1 | `USB C micro USB data cable pack Amazon` | Reliable programming and serial communication | Weeks 1-10 | Make sure cables support data, not charge-only. Check connector type for boards purchased. | $8-$15 |
| Recommended | 9V or AA battery holder pack for Arduino projects | 1 | `AA battery holder Arduino barrel jack Amazon` | Introduce portable low-voltage power concepts | Weeks 1-4 | Only use low-voltage battery packs. Avoid mains AC. | $8-$15 |

---

# Week 2

Purpose: improve lab discipline, wiring quality, and hands-on engineering setup.

| Priority | Product | Qty | Amazon Search Phrase | Why It Matters | Used In | Selection Notes | Estimated Cost |
|---|---:|---:|---|---|---|---|---:|
| Required | Wire stripper and small electronics wire cutter | 1 | `precision wire stripper cutter electronics Amazon` | Prepare wires cleanly and safely | Weeks 2-10 | Look for 20-30 AWG support. | $8-$20 |
| Recommended | Soldering iron kit with solder, stand, brass sponge | 1 | `beginner soldering iron kit electronics Amazon` | Optional transition from breadboard prototype to more durable wiring | Weeks 4-10 | Use only with supervision and ventilation. Lead-free solder preferred for home labs. | $20-$45 |
| Recommended | Heat shrink tubing assortment | 1 | `heat shrink tubing assortment electronics Amazon` | Protect soldered or joined wires | Weeks 4-10 | Useful for clean, professional wiring. | $6-$12 |

---

# Week 3

Purpose: move into sensor-based embedded systems and structured data acquisition.

| Priority | Product | Qty | Amazon Search Phrase | Why It Matters | Used In | Selection Notes | Estimated Cost |
|---|---:|---:|---|---|---|---|---:|
| Required | Sensor module kit for Arduino/ESP32 | 1 | `37 in 1 sensor kit Arduino ESP32 Amazon` | Provides temperature, light, sound, tilt, magnetic, button, and other modules for data acquisition | Weeks 3-6 | Avoid duplicate-only kits; choose one with documentation and labeled modules. | $20-$40 |
| Required | DHT22 or BME280 environmental sensor | 1 | `BME280 temperature humidity pressure sensor module Amazon` | More reliable environmental monitoring than the cheapest DHT11 | Weeks 3-5, Capstone | BME280 is preferred; DHT22 is acceptable. Check ESP32 3.3V compatibility. | $7-$15 |
| Recommended | OLED display I2C 0.96 inch | 2 | `0.96 inch OLED I2C display ESP32 Amazon` | Display local device status without a computer | Weeks 3-8 | Buy two in case one fails. Confirm I2C interface. | $8-$15 |

---

# Week 4

Purpose: introduce motion, distance, and mixed-voltage sensor integration.

| Priority | Product | Qty | Amazon Search Phrase | Why It Matters | Used In | Selection Notes | Estimated Cost |
|---|---:|---:|---|---|---|---|---:|
| Required | MPU6050 accelerometer/gyroscope module | 1 | `MPU6050 accelerometer gyroscope module Arduino ESP32 Amazon` | Motion sensing, orientation, vibration concepts | Weeks 4, 8-10 | Useful for robotics and sensor fusion exercises. | $5-$10 |
| Required | HC-SR04 ultrasonic distance sensor pack | 1 | `HC-SR04 ultrasonic distance sensor pack Amazon` | Distance measurement for automation and robotics | Weeks 4-8 | For ESP32, use a voltage divider/level shifting for echo if needed. | $6-$12 |
| Recommended | Logic level shifter module pack | 1 | `logic level shifter 3.3V 5V I2C Amazon` | Safely connect 5V modules to 3.3V ESP32 logic | Weeks 4-10 | Very useful when mixing Arduino and ESP32 modules. | $6-$12 |

---

# Week 5

Purpose: transition from sensing to actuation using motors, servos, and control concepts.

| Priority | Product | Qty | Amazon Search Phrase | Why It Matters | Used In | Selection Notes | Estimated Cost |
|---|---:|---:|---|---|---|---|---:|
| Required | Servo motor pack SG90 or MG90S | 1 | `SG90 servo motor pack Arduino Amazon` | Actuator control, PWM, mechanical movement, pan/tilt prototype | Weeks 5-8 | MG90S metal gear is more durable; SG90 is cheaper. | $10-$20 |
| Required | L298N or TB6612FNG motor driver module | 1 | `TB6612FNG motor driver module Arduino ESP32 Amazon` | Drive DC motors safely from microcontroller logic | Weeks 5-8 | TB6612FNG is usually more efficient than L298N for small motors. | $7-$15 |
| Recommended | Small DC motors with wheels | 1 | `DC gear motor wheels robot car Arduino Amazon` | Basic motor and robot drive experiments | Weeks 5-8 | Not needed if buying a full robot chassis kit in Week 6. | $10-$20 |

---

# Week 6

Purpose: introduce connected devices, data logging, and IoT architecture.

| Priority | Product | Qty | Amazon Search Phrase | Why It Matters | Used In | Selection Notes | Estimated Cost |
|---|---:|---:|---|---|---|---|---:|
| Required | ESP32 compatible Wi-Fi IoT kit or second ESP32 board | 1 | `ESP32 DevKit V1 USB C Amazon` | Separate IoT device for networking, MQTT, dashboards, and capstone reliability | Weeks 6-10 | A second ESP32 prevents delays if one board is damaged or locked in another prototype. | $8-$20 |
| Required | MicroSD card module + microSD card | 1 | `micro SD card module Arduino ESP32 Amazon` | Local data logging for sensor history and offline testing | Weeks 6-10 | Use small reliable card, 8GB-32GB is enough. | $8-$18 |
| Recommended | MQTT/IoT learning book or reference | 1 | `MQTT IoT ESP32 book Amazon` | Structured reference for IoT messaging concepts | Weeks 6-10 | Optional if he uses online documentation and tutorials. | $15-$35 |

---

# Week 7

Purpose: move from breadboard experiments to more professional prototype packaging and documentation.

| Priority | Product | Qty | Amazon Search Phrase | Why It Matters | Used In | Selection Notes | Estimated Cost |
|---|---:|---:|---|---|---|---|---:|
| Required | Project enclosure plastic electronics box | 2 | `plastic project enclosure electronics box Amazon` | Teach professional packaging, wiring, labeling, and prototype presentation | Weeks 7-10 | Choose enough room for ESP32, sensor, wiring, and USB cable access. | $10-$20 |
| Required | Dupont connector crimp kit or pre-crimped jumper cable kit | 1 | `Dupont connector kit crimp pre crimped wires Amazon` | Make cleaner removable connections for final prototype | Weeks 7-10 | Pre-crimped is easier than learning crimping immediately. | $10-$20 |
| Recommended | Label maker or cable labels | 1 | `cable labels electronics Amazon` | Professional documentation and maintainability habit | Weeks 7-10 | Simple write-on labels are fine. | $5-$20 |

---

# Week 8

Purpose: integrate sensors, motors, firmware, and power into a complete physical system.

| Priority | Product | Qty | Amazon Search Phrase | Why It Matters | Used In | Selection Notes | Estimated Cost |
|---|---:|---:|---|---|---|---|---:|
| Required | Robot car chassis kit | 1 | `Arduino robot car chassis kit 2WD Amazon` | System integration platform for sensors, motors, and control logic | Weeks 8-10 | Choose basic 2WD kit with motors, wheels, chassis, battery holder. Avoid over-complex kits initially. | $15-$35 |
| Recommended | 18650 battery holder or rechargeable battery pack | 1 | `robot car rechargeable battery pack 5V 6V Amazon` | Portable power for robot or mobile capstone | Weeks 8-10 | Only buy if comfortable with battery safety. Prefer protected battery packs over loose cells. | $15-$35 |
| Recommended | Power bank with 5V USB output | 1 | `small USB power bank 5V electronics projects Amazon` | Safe portable power for ESP32 and Raspberry Pi style devices | Weeks 6-10 | A safer option than loose lithium cells for beginners. | $15-$30 |

---

# Week 9

Purpose: purchase only what is needed for the selected capstone path.

| Priority | Product | Qty | Amazon Search Phrase | Why It Matters | Used In | Selection Notes | Estimated Cost |
|---|---:|---:|---|---|---|---|---:|
| Required | INA219 or ACS712 current sensor module | 1 | `INA219 current sensor module Arduino ESP32 Amazon` | Electrical engineering focused measurement for power/energy capstone option | Weeks 9-10 | INA219 is good for low-voltage DC measurement. Do not measure mains AC in this home internship. | $7-$15 |
| Recommended | Raspberry Pi 5 kit or Raspberry Pi Zero 2 W kit | 1 | `Raspberry Pi 5 starter kit Amazon` | Optional edge computer for dashboards, Python services, and advanced capstone integration | Weeks 9-10+ | Optional. ESP32 alone is enough. Buy only if he wants Linux/Python edge computing experience. | $60-$130 |
| Recommended | USB webcam or Pi camera | 1 | `USB webcam Raspberry Pi camera Amazon` | Optional computer vision extension for capstone | Week 10+ | Only for stretch goals. Not needed for core program. | $15-$40 |

---

# Week 10

Purpose: polish the final prototype and prepare a professional demo.

| Priority | Product | Qty | Amazon Search Phrase | Why It Matters | Used In | Selection Notes | Estimated Cost |
|---|---:|---:|---|---|---|---|---:|
| Required | Poster board or presentation clicker | 1 | `presentation clicker Amazon` | Final engineering review and demo professionalism | Week 10 | A clicker is optional if presenting from laptop. Poster board can help for in-person demo. | $10-$25 |
| Required | Cable ties, adhesive mounts, double-sided tape | 1 | `cable ties adhesive mounts double sided tape electronics Amazon` | Finish prototype cleanly for demo and portfolio photos | Week 10 | Professional cable management improves final presentation quality. | $7-$15 |
| Recommended | Tripod phone holder | 1 | `phone tripod holder desk Amazon` | Record demos for GitHub/LinkedIn portfolio | Week 10 | Good lighting and stable video improve portfolio evidence. | $10-$25 |

---

# Recommended Purchase Bundles

## Minimum Budget Bundle

Buy this if the goal is to complete the program with the lowest practical cost:

- ESP32 starter kit with sensors
- Digital multimeter
- Extra breadboard/jumper kit
- Component kit
- DHT22 or BME280 sensor
- HC-SR04 ultrasonic sensor
- Servo motor pack
- TB6612FNG or L298N motor driver
- Project enclosure
- Cable ties and finishing supplies

Estimated total: **$120–$220** depending on kit quality and what is already available.

## Strong Recommended Bundle

Buy this if the goal is a stronger portfolio and fewer delays:

- Everything in the Minimum Budget Bundle
- Arduino Uno starter kit
- Sensor module kit
- OLED displays
- MPU6050 motion sensor
- Robot chassis kit
- MicroSD module
- Pre-crimped wire kit
- Helping hands / PCB holder
- Wire stripper/cutter

Estimated total: **$220–$400**.

## Advanced Optional Bundle

Buy this only if he is highly engaged or wants to extend the program after 10 weeks:

- Raspberry Pi 5 kit or Raspberry Pi Zero 2 W kit
- USB webcam or Pi camera
- USB oscilloscope
- Better soldering station
- Protected rechargeable battery system

Estimated additional cost: **$120–$300+**.

---

# Capstone-Based Buying Decision

By Week 9, choose one primary capstone direction before buying optional items.

## Capstone Option A — Smart Energy Monitoring System

Best for a student who wants a stronger Electrical Engineering signal.

Required extra items:

- INA219 current sensor module
- Extra project enclosure
- OLED display
- MicroSD card module

Do **not** measure household AC mains. Keep this as a low-voltage DC energy monitor using USB-powered devices, battery packs, small DC loads, LEDs, motors, or lab-safe circuits.

## Capstone Option B — Environmental IoT Monitoring Platform

Best for a balanced embedded systems + IoT portfolio.

Required extra items:

- BME280 sensor
- OLED display
- ESP32 board
- MicroSD module
- Project enclosure

## Capstone Option C — Autonomous Sensor Rover

Best for robotics and automation exposure.

Required extra items:

- Robot chassis
- Motor driver
- Ultrasonic sensor
- MPU6050
- Servo motor
- Portable 5V power bank or safe robot battery pack

---

# Weekly Purchase Checkpoints


## Pre-Program / Week 0

Before moving forward, confirm:

- [ ] Required purchased: ESP32 Development Board Starter Kit with sensors and breadboard
- [ ] Required purchased: Digital Multimeter
- [ ] Required purchased: Breadboard + Jumper Wire Assortment
- [ ] Required purchased: Resistor, LED, capacitor, potentiometer electronics component kit
- [ ] Required purchased: Safety glasses
- [ ] Recommended decision made: Helping hands / PCB holder
- [ ] Recommended decision made: Small electronics storage organizer

## Week 1

Before moving forward, confirm:

- [ ] Required purchased: Arduino Uno R3 compatible board or Arduino starter kit
- [ ] Required purchased: USB data cables pack compatible with ESP32/Arduino
- [ ] Recommended decision made: 9V or AA battery holder pack for Arduino projects

## Week 2

Before moving forward, confirm:

- [ ] Required purchased: Wire stripper and small electronics wire cutter
- [ ] Recommended decision made: Soldering iron kit with solder, stand, brass sponge
- [ ] Recommended decision made: Heat shrink tubing assortment

## Week 3

Before moving forward, confirm:

- [ ] Required purchased: Sensor module kit for Arduino/ESP32
- [ ] Required purchased: DHT22 or BME280 environmental sensor
- [ ] Recommended decision made: OLED display I2C 0.96 inch

## Week 4

Before moving forward, confirm:

- [ ] Required purchased: MPU6050 accelerometer/gyroscope module
- [ ] Required purchased: HC-SR04 ultrasonic distance sensor pack
- [ ] Recommended decision made: Logic level shifter module pack

## Week 5

Before moving forward, confirm:

- [ ] Required purchased: Servo motor pack SG90 or MG90S
- [ ] Required purchased: L298N or TB6612FNG motor driver module
- [ ] Recommended decision made: Small DC motors with wheels

## Week 6

Before moving forward, confirm:

- [ ] Required purchased: ESP32 compatible Wi-Fi IoT kit or second ESP32 board
- [ ] Required purchased: MicroSD card module + microSD card
- [ ] Recommended decision made: MQTT/IoT learning book or reference

## Week 7

Before moving forward, confirm:

- [ ] Required purchased: Project enclosure plastic electronics box
- [ ] Required purchased: Dupont connector crimp kit or pre-crimped jumper cable kit
- [ ] Recommended decision made: Label maker or cable labels

## Week 8

Before moving forward, confirm:

- [ ] Required purchased: Robot car chassis kit
- [ ] Recommended decision made: 18650 battery holder or rechargeable battery pack
- [ ] Recommended decision made: Power bank with 5V USB output

## Week 9

Before moving forward, confirm:

- [ ] Required purchased: INA219 or ACS712 current sensor module
- [ ] Recommended decision made: Raspberry Pi 5 kit or Raspberry Pi Zero 2 W kit
- [ ] Recommended decision made: USB webcam or Pi camera

## Week 10

Before moving forward, confirm:

- [ ] Required purchased: Poster board or presentation clicker
- [ ] Required purchased: Cable ties, adhesive mounts, double-sided tape
- [ ] Recommended decision made: Tripod phone holder

---

# Parent/Mentor Notes

The best purchasing discipline is to connect every item to a deliverable. If he cannot explain what the item is for, delay the purchase. This builds engineering judgment and avoids turning the program into a collection of unused parts.

A useful weekly review question is: **What did this purchase help you measure, control, automate, or communicate?**

