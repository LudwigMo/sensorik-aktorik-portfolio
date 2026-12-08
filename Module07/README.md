# Module 7 – Motors, Motion & Connectivity

In this module, we used distance measurements to control a servo, operated a solenoid lock through a relay, and transmitted temperature readings over Wi-Fi. We documented Tasks 2, 3 and 4 through hardware tests, current and temperature measurements, serial output and browser screenshots.

## Learning Goals

### LG1 – Sensor-Controlled Motion

Use distance measurements to command a servo and verify how the actuator responds to changes in the measured distance.

**Evidence:** [Task 2](#task-2-distance-controlled-servo)

### LG2 – Hysteresis and Interlock Control

Compare a single threshold with hysteresis and implement an interlock that overrides the normal motion command.

**Evidence:** [Task 2](#task-2-distance-controlled-servo)

### LG3 – Relay and Solenoid Control

Control a solenoid lock using a relay and an independent power supply, with a bounded activation time and a cooldown period.

**Evidence:** [Task 3](#task-3-solenoid-lock-and-temperature-measurement)

### LG4 – Current and Temperature Measurement

Measure the lock's activation current and observe its housing temperature after a short activation, distinguishing measured results from untested operating limits.

**Evidence:** [Task 3](#task-3-solenoid-lock-and-temperature-measurement)

### LG5 – Wireless Measurement Transmission

Transmit a measured temperature over Wi-Fi and display it on a webpage hosted by the ESP32.

**Evidence:** [Task 4](#task-4-wireless-temperature-monitoring)

### LG6 – Communication Failure and Recovery

Distinguish sensor unavailability from network failure and verify that temperature updates recover after reconnecting.

**Evidence:** [Task 4](#task-4-wireless-temperature-monitoring)

---

## Task 2: Distance-Controlled Servo

**Proves:** [LG1](#lg1-sensor-controlled-motion), [LG2](#lg2-hysteresis-and-interlock-control)

We connected an M5Stack VL53L0X ToF distance sensor, an SG90 servo and an interlock button to an ESP32. We used PlatformIO with the VL53L0X and ESP32Servo libraries.

| **Component** | **ESP32 connection** |
|---|---|
| ToF SDA | GPIO21 |
| ToF SCL | GPIO22 |
| ToF supply | 5 V and GND |
| Servo signal | GPIO18 |
| Servo supply | 5 V and GND |
| Interlock button | GPIO19 and GND, using `INPUT_PULLUP` |

### Control Logic

We configured the servo for 50 Hz and used a pulse range of 1000–2000 µs. We applied two distance thresholds:

| **Condition** | **Commanded behaviour** |
|---|---|
| Distance ≤30 cm | Set the near state and command 120°. |
| Distance ≥35 cm | Clear the near state and command 60°. |
| Distance between 30 cm and 35 cm | Retain the previous state. |
| Interlock active | Clear the near state and command 60°. |
| Timeout, zero reading or distance >2000 mm | Return to the default state and command 60°. |

We printed both the calculated single-threshold angle and the hysteresis angle. The servo followed the hysteresis controller; the single-threshold calculation was used only for comparison.

### Threshold Comparison

We moved the target around the 30 cm threshold. The calculated single-threshold output switched between 60° and 120° as the measured distance crossed 30 cm. The hysteresis output remained at 120° until the distance reached the upper threshold.

We also observed that a distance of approximately 31.7 cm could correspond to either 60° or 120°, depending on the previous state. This demonstrated that the controller retained its state within the hysteresis band.

### Interlock Test

We activated the interlock while the target was within the near range. The serial output changed to `Interlock active`, and the controller commanded the default angle of 60°.

**Result:** We verified distance-controlled servo motion, stable hysteresis behaviour around the threshold and an interlock override. The serial output showed commanded angles; we did not independently measure the physical shaft angle.

**Portfolio evidence:**

- [Task 2 PlatformIO project](./codes/Task2/)
- [Servo control firmware](./codes/Task2/src/main.cpp)
- [PlatformIO configuration](./codes/Task2/platformio.ini)

## Task 3: Solenoid Lock and Temperature Measurement

**Proves:** [LG3](#lg3-relay-and-solenoid-control), [LG4](#lg4-current-and-temperature-measurement)

We connected a solenoid lock through a relay and powered the lock from an independent 12 V DC supply. We used a button to request an activation and attached a DS18B20 probe to the lock housing to observe temperature.

| **Component** | **Connection** |
|---|---|
| Relay signal | GPIO23 |
| Relay module supply | 5 V and ESP32 GND |
| Button | GPIO19 and GND, using `INPUT_PULLUP` |
| DS18B20 data | GPIO4 |
| DS18B20 supply | 3.3 V and GND |
| Pull-up resistor | Measured 5.03 kΩ between GPIO4 and 3.3 V |
| Lock supply | Independent 12 V DC supply |

We connected the load circuit from the supply positive terminal to relay COM, from relay NO to the lock positive wire, and from the lock negative wire back to the supply negative terminal.

### Activation and Cooldown

We implemented three states: `READY`, `ACTIVE` and `COOLDOWN`.

Each accepted button press activated the relay for 500 ms. The program then switched the relay off and enforced a 5 s cooldown before accepting another activation.

We used 30 ms button debouncing and responded only to a new press. Holding the button did not repeatedly activate the lock. Presses during activation or cooldown were ignored.

We used `millis()` for timing and asynchronous temperature conversion. The serial output recorded relay events, elapsed test time, temperature and the number of accepted activation cycles.

**Result:** With the independent supply, we observed clear latch movement. We verified relay activation, automatic switch-off and the return to `READY` after cooldown.

### Current Measurement

We connected a multimeter in series with the lock and recorded approximately **0.37 A** during activation.

This was the displayed current during a short pulse. We did not separately resolve the initial pull-in current and holding current.

### Temperature Observation

We recorded the following temperatures after one 500 ms activation. The cycle counter remained at 1 throughout the observation period.

| **Measurement point** | **Temperature** |
|---|---:|
| Before activation | 29.31 °C |
| 30 s | 29.12 °C |
| 60 s | 29.00 °C |
| 120 s | 28.81 °C |

We observed a net decrease of 0.50 °C over the observation period. The measurements therefore showed cooling rather than a net temperature rise after this single pulse.

This was not a continuous two-minute energization test. We did not establish a maximum continuous operating time or validate a repeated-duty thermal limit.

### Troubleshooting

The button initially behaved inconsistently because a wire was inserted into the wrong breadboard row. We corrected the connection and verified normal button-triggered operation.

We also recorded one temporary temperature-sensor disconnection after relay switching. Subsequent readings recovered, but we did not determine the cause.

We did not add an external flyback diode across the lock or verify whether internal suppression was present. Our observations demonstrate short-pulse operation rather than long-term switching reliability.

**Portfolio evidence:**

- [Task 3 PlatformIO project](./codes/Task3/)
- [Lock control and temperature firmware](./codes/Task3/src/main.cpp)
- [PlatformIO configuration](./codes/Task3/platformio.ini)
- [Hardware setup](./pictures/IMG_7667.jpeg)
- [Lock movement video](./pictures/IMG_7662.mp4)
- [Current measurement video](./pictures/IMG_7678.mp4)
- [Initial temperature and activation](./pictures/image(20261208-184523).png)
- [Temperature at 30 seconds](./pictures/image(20261208-184531).png)

## Task 4: Wireless Temperature Monitoring

**Proves:** [LG5](#lg5-wireless-measurement-transmission), [LG6](#lg6-communication-failure-and-recovery)

We used an MH-ET LIVE ESP32 MiniKIT to read the DS18B20 probe and host a temperature webpage. The relay and lock were not required for this task.

| **Probe connection** | **ESP32 connection** |
|---|---|
| Red wire | 3.3 V |
| Blue wire | GND |
| Yellow wire | GPIO4 |
| Measured 5.03 kΩ pull-up resistor | Between GPIO4 and 3.3 V |

The unused ESP32 visible on the left of the setup photograph was not part of this test.

### Wireless Connection

We configured the ESP32 as a Wi-Fi access point named `Module7-ESP32`, connected a phone to it and opened `http://192.168.4.1`.

The ESP32 hosted the webpage and provided JSON measurements through the `/data` endpoint. After each completed request, the browser waited one second before requesting data again. We set a request timeout of three seconds.

The webpage displayed temperature, connection status, the time of the latest successful update and a sample counter. The sample counter counted measurement attempts on the ESP32 and continued increasing while the phone was disconnected.

### Failure and Recovery Tests

We first opened the webpage without the probe connected. The page reported `Temperature sensor unavailable` while the network connection remained active.

After connecting the probe and restarting the board, we verified normal temperature readings. We then disabled Wi-Fi on the phone and returned to the existing webpage without refreshing it. Finally, we reconnected the phone to the ESP32 hotspot.

| **Test** | **Observed result** |
|---|---|
| Probe unavailable | `Temperature sensor unavailable`; the page remained connected. |
| Normal connection | 27.62 °C, `Connected`, Sample 26. |
| Phone Wi-Fi disconnected | `No current reading` and `Connection lost`; the last received sample number remained 33. |
| Phone reconnected | 27.62 °C and `Connected`; the sample number advanced to 90. |

**Result:** We verified wireless temperature transmission, a visible connection-loss message and recovery after reconnection. During communication failure, the page removed the displayed temperature rather than presenting an old reading as current.

### Troubleshooting

The original ESP32 repeatedly reported `Brownout detector was triggered` during our attempts to start Wi-Fi.

We changed to an MH-ET LIVE ESP32 MiniKIT and selected `mhetesp32minikit` in the PlatformIO configuration. We entered download mode by connecting GPIO0 to GND during startup. After uploading, we removed the connection and restarted the board.

The replacement setup successfully hosted the webpage. We did not isolate the original brownout issue to a specific component.

**Portfolio evidence:**

- [Task 4 PlatformIO project](./codes/Task4/)
- [Web server and temperature firmware](./codes/Task4/src/main.cpp)
- [PlatformIO configuration](./codes/Task4/platformio.ini)
- [Hardware setup](./pictures/IMG_7685.jpeg)
- [Sensor unavailable](./pictures/IMG_7684.png)
- [Normal temperature reading](./pictures/IMG_7686.png)
- [Connection lost](./pictures/IMG_7687.png)
- [Connection restored](./pictures/IMG_7688.png)

## Study log

- **Task 2.** We compared a single threshold with hysteresis and observed that hysteresis prevented repeated changes around 30 cm. We also verified that the interlock overrode the distance-based command.
- **Task 3.** We obtained clear latch movement using an independent 12 V supply. We corrected a misplaced button wire, measured approximately 0.37 A during activation and observed housing temperature after one short pulse. A repeated-duty test would be needed to investigate heating under repeated operation.
- **Task 4.** We resolved the immediate Wi-Fi startup problem by changing to the MiniKIT, then verified temperature transmission, connection-loss detection and recovery. The tests also distinguished an unavailable sensor from a disconnected network.
