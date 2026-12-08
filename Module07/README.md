# Task 2 – Distance-Controlled Servo

We used an ESP32 and a VL53L0X time-of-flight (ToF) sensor to control an SG90 servo. We compared a single distance threshold with hysteresis and added a push button that overrides the distance-based command.

## Hardware and wiring

| Component | Signal | Connection |
|---|---|---|
| M5Stack ToF (VL53L0X) | SDA | ESP32 GPIO21 |
| M5Stack ToF (VL53L0X) | SCL | ESP32 GPIO22 |
| M5Stack ToF (VL53L0X) | Power | 5 V and common GND |
| SG90 servo | Control signal | ESP32 GPIO18 |
| SG90 servo | Power | 5 V and common GND |
| Push button | Active-low input | Between GPIO19 and GND, configured with `INPUT_PULLUP` |

[ESP32, ToF sensor, SG90 servo, and interlock button wiring](pictures/task2-setup.jpg)

## Control logic

- At **30 cm or closer**, we command the servo to **120°**.
- At **35 cm or farther**, we command the servo to **60°**.
- Between **30 and 35 cm**, we keep the previous target angle. The two thresholds create a **5 cm hysteresis band**.
- Pressing the interlock button overrides the distance rule and commands **60°**. An invalid distance reading or a measurement timeout also returns the target to **60°**.

## Test results

### Single threshold and hysteresis

We printed two target angles for each valid distance reading. The single-threshold calculation switched at 30 cm, and the program sent the hysteresis command to the servo.

| Measured distance | Single-threshold calculation | Hysteresis command |
|---:|---:|---:|
| 29.1 cm | 120° | 120° |
| 32.0 cm | 60° | 120° |
| 28.0 cm | 120° | 120° |
| 31.1 cm | 60° | 120° |
| 31.3 cm | 60° | 120° |
| 28.7 cm | 120° | 120° |

The single-threshold calculation switched four times as the distance crossed 30 cm. The hysteresis command stayed at 120° throughout this sequence.

[Serial output showing four single-threshold switches and a steady hysteresis command](pictures/task2-threshold-comparison.png)

### Behavior inside the hysteresis band

We recorded the same distance of **31.7 cm** in two tests. When we moved the target away from **29.9 cm**, the command stayed at **120°**. When we moved the target closer from **36.5 cm**, the command stayed at **60°**. Inside the hysteresis band, the target angle therefore depended on the previous state.

**Moving away · 120° held at 31.7 cm**

[Serial output showing the 120-degree command held at 31.7 cm](pictures/task2-hysteresis-near-to-far.png)

**Moving closer · 60° held at 31.7 cm**

[Serial output showing the 60-degree command held at 31.7 cm](pictures/task2-hysteresis-far-to-near.png)

### Button interlock

We kept the target at approximately **25 cm** and pressed and released the interlock button.

| Button state | Serial output |
|---|---|
| Before pressing | 25.3 cm, target 120° |
| Pressed | `Interlock active`, target 60° |
| Released | 25.4 cm, target 120° |

The button temporarily overrode the distance-based command even though the target remained within 30 cm. In an earlier run, we also observed `Invalid distance` messages. The program returned the target angle to 60° when those readings occurred.

[Serial output showing the interlock override and return to 120 degrees after release](pictures/task2-interlock.png)

## Reproduce the experiment

Open a terminal in the `Module7` folder. Upload the program and open the serial monitor.

```powershell
pio run -t upload
pio device monitor -b 115200
```

1. Move the target to about 28 cm, then move it back and forth across 30 cm without reaching 35 cm. Compare the single-threshold calculation and the hysteresis command.
2. Approach approximately 32 cm once from below 30 cm and once from above 35 cm. Check whether each run retains its previous target angle.
3. Hold the target at approximately 25 cm. Press and release the button and check for the **120° → 60° → 120°** sequence.

# Task 3 – Relay-Controlled Drawer Lock

## Objective

We controlled a solenoid drawer lock using an ESP32, a relay and a push button. We implemented a limited activation time and a cooldown period, measured the lock current, and monitored the lock housing temperature using a DS18B20 probe.

## Hardware and Wiring

| Component | Connection |
|---|---|
| Relay module `+` | ESP32 VIN / 5 V |
| Relay module `−` | ESP32 GND |
| Relay module `S` | GPIO23 |
| Push button | GPIO19 and GND |
| DS18B20 power, red wire | ESP32 3V3 |
| DS18B20 ground, blue wire | ESP32 GND |
| DS18B20 data, yellow wire | GPIO4 |
| Pull-up resistor, measured 5.03 kΩ | Between GPIO4 and 3V3 |
| Independent 12 V DC supply positive | Relay COM |
| Relay NO | Lock positive, red wire |
| Lock negative, black wire | Independent supply negative |
| Relay NC | Not connected |

We powered the lock from an independent 12 V DC supply. The ESP32 controlled the relay module. We fixed the temperature probe against the metal lock housing using tape.

We did not install an external flyback diode in this setup. Internal suppression in the lock was not verified. Suppression of the lock's switching transient remains an improvement to the circuit.

![Hardware setup](pictures/task3-setup.jpg)

## Software

- [PlatformIO configuration](platformio.ini)
- [Source code](src/main.cpp)

We used the Arduino framework with the OneWire and DallasTemperature libraries.

The button uses `INPUT_PULLUP`: pressing it connects GPIO19 to GND. We applied a 30 ms debounce interval and responded only to a new button press.

| State | Behaviour |
|---|---|
| Ready | A new button press activates the relay. |
| Active | The relay remains on for 500 ms, then switches off. |
| Cooldown | Further presses are ignored for 5 seconds after switch-off. |

Holding the button does not repeatedly activate the lock. A new activation requires releasing and pressing the button again after cooldown.

We used `millis()` for the activation and cooldown timing. Temperature conversion runs asynchronously, and temperature reads occur while the relay is off.

The serial output records elapsed time since the first accepted press, temperature and the number of accepted activations.

### Upload and Serial Monitor

From the Task3 directory:

```powershell
pio run -t upload
pio device monitor -b 115200
```

We close the serial monitor with `Ctrl+C` before uploading.

## Functional Tests

| Test | Observed result |
|---|---|
| Press the button once | The lock visibly moves and returns after the short activation. |
| Press during cooldown | The request is ignored. |
| Release and press after cooldown | A new activation is accepted. |
| Hold the button | No repeated activation occurs. |
| Read temperature during operation | Temperature logging continues; one transient read failure was recorded after relay switch-off. |

![Relay switching and cooldown](pictures/task3-control-test.png)

[Watch the lock demonstration](pictures/task3-lock-demo.mp4)

## Current Measurement

We connected a UNI-T UT131C multimeter in series between the relay output and the lock positive lead, using its DC 10 A range.

| Parameter | Result |
|---|---:|
| Supply voltage | 12 V DC |
| Programmed activation time | 0.5 s |
| Observed current display | Approximately 0.37 A |

The activation was short relative to the meter's display update. We therefore report **0.37 A as the observed display value**, rather than a verified startup peak or steady holding current.

Separate pull-in and holding currents were not resolved. A comparison with the lock's rated current remains pending because its current rating was not recorded.

[Watch the current measurement](pictures/task3-current-measurement.mp4)

## Temperature Measurement

We monitored the lock housing after **one 0.5-second activation**. The activation counter remained at `Cycles: 1` throughout the following observations.

The times below are elapsed observation times after the first activation; they are not continuous energization durations.

| Observation time | Housing temperature | Change from initial |
|---|---:|---:|
| Before activation | 29.31 °C | — |
| 30 s | 29.12 °C | −0.19 °C |
| 60 s | 29.00 °C | −0.31 °C |
| 120 s | 28.81 °C | −0.50 °C |

We observed a gradual decrease in housing temperature over the two-minute observation period. No net temperature rise was visible at these recorded times.

This single-pulse measurement does not establish the temperature under continuous energization or repeated operation. It also does not determine the maximum permissible on-time or a thermally validated cooldown period.

[Initial temperature and first activation](pictures/task3-temperature-initial.png)

[Temperature at 30 seconds](pictures/task3-temperature-30s.png)

[Temperature at 60 seconds](pictures/task3-temperature-60s.png)

[Temperature at 120 seconds](pictures/task3-temperature-120s.png)

## Problems and Troubleshooting

### Button connection

We initially observed missed button presses and an unexpected activation. We found that a button wire was inserted into the wrong breadboard position. After correcting the connection, repeated button-triggered relay operation worked again.

### Temperature read failure

We recorded `Temperature sensor disconnected` immediately after relay switch-off in the temperature experiment. Subsequent readings recovered automatically.

The message indicates a failed sensor read; it does not establish that the probe was physically unplugged. Switching interference or an intermittent connection are possible explanations, but the cause was not confirmed.

## Conclusion and Limitations

We demonstrated button-controlled lock activation, automatic switch-off after 0.5 seconds, a 5-second cooldown and prevention of repeated activation while the button is held.

We observed approximately 0.37 A on the multimeter during a short activation and recorded housing temperatures at 30, 60 and 120 seconds after a single pulse.

The 0.5-second on-time and 5-second cooldown are our implemented test settings, not manufacturer-validated thermal limits. Further work includes resolving pull-in and holding currents, comparing them with the lock rating, verifying transient suppression, and evaluating repeated-operation heating within the lock's specified duty limits.
