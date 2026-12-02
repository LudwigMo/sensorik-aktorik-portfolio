
# Task 2 – Distance-Controlled Servo with Hysteresis and Interlock

We used a VL53L0X time-of-flight sensor to control an SG90 servo with an ESP32. We compared a single distance threshold with hysteresis and added a push button that overrides the distance-based servo command.

## Hardware and connections

| Component | Signal | Connection |
|---|---|---|
| M5Stack ToF (VL53L0X) | SDA | ESP32 GPIO21 |
| M5Stack ToF (VL53L0X) | SCL | ESP32 GPIO22 |
| M5Stack ToF (VL53L0X) | Power | 5 V and common GND |
| SG90 servo | Control signal | ESP32 GPIO18 |
| SG90 servo | Power | 5 V and common GND |
| Interlock button | Active-low input | Between GPIO19 and GND, with `INPUT_PULLUP` |

## Control logic

- At **30 cm or closer**, we command the servo to **120°**.
- At **35 cm or farther**, we command it to **60°**.
- Between **30 and 35 cm**, we keep the previous target angle. This gives a **5 cm hysteresis band**.
- When the interlock button is pressed, we override the distance rule and command **60°**. A measurement timeout or an invalid reading also returns the command to **60°**.

## Test results

### Single threshold vs. hysteresis

We calculated a second target angle using only the 30 cm threshold and printed it alongside the hysteresis command. The servo followed the hysteresis command.

| Measured distance | Single-threshold calculation | Hysteresis command |
|---:|---:|---:|
| 29.1 cm | 120° | 120° |
| 32.0 cm | 60° | 120° |
| 28.0 cm | 120° | 120° |
| 31.1 cm | 60° | 120° |
| 31.3 cm | 60° | 120° |
| 28.7 cm | 120° | 120° |

The single-threshold calculation switched four times as the reading crossed 30 cm. The hysteresis command stayed at 120° throughout this sequence.

### Behavior inside the hysteresis band

We recorded two different commands at the same measured distance of **31.7 cm**. When we moved the target away from **29.9 cm**, the command stayed at **120°**. When we moved it closer from **36.5 cm**, the command stayed at **60°**. The previous state therefore determined the command inside the hysteresis band.

### Button interlock

We held the target at approximately **25 cm**. Before pressing the button, the serial monitor showed **25.3 cm** and a **120°** command. Pressing the button produced `Interlock active` and changed the command to **60°**. After release, the monitor showed **25.4 cm** and the command returned to **120°**.

During an earlier run, we also observed `Invalid distance` messages. When that happened, the controller commanded the default position of 60°. We repeated the button test with the target held at approximately 25 cm to verify the interlock separately.

## Run the experiment

From the PlatformIO project directory, upload the firmware and open the serial monitor:

```sh
pio run -t upload
pio device monitor -b 115200
