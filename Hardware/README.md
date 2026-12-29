# Hardware

This page records the hardware checked out for Sensorik & Aktorik and the equipment my partners and I used in the documented experiments and final project.

## Checkout Record

The checkout date is unrecorded.

- 20 socket-to-socket (female-to-female) Dupont jumper wires
- 1 large solderless breadboard
- 1 medium solderless breadboard

[Checkout documentation video](https://youtu.be/yXirMBP3x4U)

## Hardware Used in the Experiments

| Experiment | Hardware |
| --- | --- |
| [Module 1 – Foundations, Measurement and Sensor Chain](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module01) | ESP32, push button, indicator LED, B10K potentiometer, LDR and 10 kΩ divider resistor |
| [Module 2 – Communication Buses](https://github.com/LudwigMo/sensorik-aktorik-portfolio/tree/main/Module02) | ESP8266 D1 mini, ESP32 used for logic capture, SE95 temperature sensor and LCD1602 with I²C interface |
| [Module 3 – Characterization, Calibration and Filtering](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module03) | ESP32 ADC, LDR, DS18B20 probe and potentiometer for step-response tests |
| [Module 4 – Liquid Level and Motion](https://github.com/LudwigMo/sensorik-aktorik-portfolio/tree/main/Module04) | ESP32, HC-SR04 ultrasonic sensor, two 5 kΩ resistors, HD-38 module with two-prong probe, and M5Stick-S3 with built-in BMI270 IMU |
| [Module 5 – LED Control](https://github.com/LudwigMo/sensorik-aktorik-portfolio/tree/main/Module05) | ESP32, discrete LED and 220 Ω resistor, common-cathode RGB LED module with 150 Ω onboard resistors, and eight-pixel addressable LED stick with a data-line series resistor |
| [Module 6 – LED Animation, Sound & Interactive Installations](../Module06/README.md) | ESP32 MiniKit, M5Stick-S3 with built-in microphone and IMU, 32 × 32 HUB75 RGB LED panel, HUB75 ribbon cable, and separate 5 V / 4 A panel supply |
| [Module 7, Task 1 – Motor Bench (partner record)](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module07) | SG90 servo, 5 V 28BYJ-48 stepper with ULN2003 driver, two-wire brushed DC motor with worm shaft, Mega-F5 shield and multimeter |
| [Module 7, Task 2 – Distance-Controlled Servo](../Module7_Task234/Task2/README.md) | ESP32 DevKit-compatible board, VL53L0X time-of-flight sensor module, SG90 servo, and interlock push button |
| [Module 7, Task 3 – Solenoid Lock and Temperature Measurement](../Module7_Task234/Task3/README.md) | ESP32, relay module, 12 V DC solenoid lock, separate 12 V DC supply, push button, DS18B20 temperature probe, and a pull-up resistor measured at 5.03 kΩ |
| [Module 7, Task 4 – Temperature Monitoring over Wi-Fi](../Module7_Task234/Task4/README.md) | MH-ET LIVE ESP32 MiniKIT, DS18B20 probe, 5.03 kΩ measured pull-up resistor, and a phone used to test the monitoring page |
| [Module 8 – Motion Pool (Second Game Prototype)](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module08) | M5Stick-S3 with integrated BMI270 three-axis accelerometer and three-axis gyroscope, USB data cable, and a computer for sensor processing and 3D game visualization |
| [Module 8 – Motion Pool (Final Team Project)](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/main/Module08/README.md) | M5Stick-S3 with BMI270 IMU, ESP32 MiniKit, 32 × 32 HUB75 RGB LED panel, HUB75 connection cable, MEAN WELL GST25B05-P1J 5 V / 4 A external power supply, and a computer-based gaming platform |

The multimeter was used in later actuator experiments to check resistance and measure current. Module 1 voltage estimates were calculated from ADC readings.

## Connectivity Classification Table

GPIO numbers refer to the board in the linked experiment. Consult the corresponding setup before reusing a pin assignment on a different board.

| Interface | Device or connection | Wiring and configuration | Documentation |
| --- | --- | --- | --- |
| Digital GPIO | ESP32 button and LED | Button input on GPIO19 and LED output on GPIO18. | [Module 1 circuit notes](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module01/potentiometer-adc/README.md) |
| Analog ADC | Potentiometer and LDR divider | Both experiments used GPIO34. The potentiometer wiper went to GPIO34, with its outer terminals on 3.3 V and GND. The LDR connected from 3.3 V to the ADC node, with 10 kΩ from the node to GND. | [Potentiometer](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module01/potentiometer-adc) and [LDR](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module01/ldr-divider) |
| I²C | SE95 and LCD1602 on a shared ESP8266 D1 mini bus | SDA → D2 (GPIO4), SCL → D1 (GPIO5), common GND. The scan found the SE95 at `0x4F` and LCD1602 at `0x27`. A separate ESP32 captured SDA/SCL on GPIO21/GPIO19. | [Module 2](https://github.com/LudwigMo/sensorik-aktorik-portfolio/tree/main/Module02) |
| 1-Wire | DS18B20 characterization | Probe data connected to ESP32 GPIO4. See the characterization record for the setup and thermal response tests. | [Module 3 DS18B20](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module03/ds18b20) |
| Trigger and echo timing | HC-SR04 → ESP32 | TRIG → GPIO18, ECHO → GPIO19 through a divider made from two 5 kΩ resistors. | [Module 4](https://github.com/LudwigMo/sensorik-aktorik-portfolio/tree/main/Module04) |
| Digital GPIO and onboard IMU | HD-38 and M5Stick-S3 | HD-38 DO → ESP32 GPIO27, with 3.3 V and GND. The M5Stick-S3 used its integrated BMI270 for motion measurements. | [Module 4](https://github.com/LudwigMo/sensorik-aktorik-portfolio/tree/main/Module04) |
| LED PWM | Discrete LED and RGB LED module | Discrete LED driven from GPIO16 through 220 Ω. RGB channels R/G/B → GPIO16/17/18, with the common cathode to GND. | [Module 5](https://github.com/LudwigMo/sensorik-aktorik-portfolio/tree/main/Module05) |
| Addressable LED data | ESP32 → eight-pixel LED stick | DIN → GPIO16 through a series resistor, common GND and USB-fed VIN supply as used in the experiment. Firmware used ESP32 RMT and GRB colour order. | [Module 5](https://github.com/LudwigMo/sensorik-aktorik-portfolio/tree/main/Module05) |
| HUB75 parallel RGB | ESP32 MiniKit → 32 × 32 LED panel | Worksheet View B mapping. Documented signals include R1 → GPIO25, R2 → GPIO14, A → GPIO23, CLK → GPIO16, LAT → GPIO4, and OE → GPIO15. The panel used a separate 5 V / 4 A supply with ground shared with the ESP32. | [Module 6, Task 1](../Module06/README.md#task-1-first-light-and-the-power-ceiling) |
| Logic-level UART | M5Stick-S3 → ESP32 MiniKit | Stick G1 (TX) → MiniKit IO32 (RX), with common GND. The Stick sent newline-terminated readings at 115200 baud. | [Module 6, Task 2](../Module06/README.md#task-2-breathe-and-listen) and [Task 3](../Module06/README.md#task-3-tap-to-change-colour) |
| Stepper driver and DC motor control | ESP32 → ULN2003 and Mega-F5 motor outputs | Stepper driver IN1–IN4 used GPIO25/26/27/33 and common GND. The brushed motor used the first shield output pair, with D16/D17 controlling direction and PWM applied in the documented test. | [Module 7, Task 1, partner record](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module07) |
| I²C | VL53L0X ToF module → ESP32 | SDA → GPIO21, SCL → GPIO22, GND → GND. The particular breakout in this experiment was connected to 5 V as documented in the setup. | [Module 7, Task 2](../Module7_Task234/Task2/README.md) |
| PWM | ESP32 → SG90 servo | Signal → GPIO18, power → 5 V, GND → GND. Firmware used 50 Hz and a 1000–2000 µs pulse range. | [Module 7, Task 2](../Module7_Task234/Task2/README.md) |
| Digital GPIO input | Push button → ESP32 | Button between GPIO19 and GND, configured as `INPUT_PULLUP`. Used as an interlock in Task 2 and a lock trigger in Task 3. | [Module 7, Task 2](../Module7_Task234/Task2/README.md) and [Task 3](../Module7_Task234/Task3/README.md) |
| Digital GPIO output and relay contacts | ESP32 → relay → solenoid lock | Relay input → GPIO23, module supply → 5 V and GND. On the load side, 12 V supply positive → COM, NO → lock positive, and lock negative → supply negative. | [Module 7, Task 3](../Module7_Task234/Task3/README.md) |
| 1-Wire | DS18B20 probe → ESP32 | Data → GPIO4, power → 3.3 V, GND → GND. The pull-up resistor between data and 3.3 V measured 5.03 kΩ. | [Module 7, Task 3](../Module7_Task234/Task3/README.md) and [Task 4](../Module7_Task234/Task4/README.md) |
| Wi-Fi and HTTP | Phone ↔ ESP32 MiniKIT | The phone joined the ESP32 access point. The browser opened the local monitoring page at `http://192.168.4.1`, which retrieved readings from `/data`. | [Module 7, Task 4](../Module7_Task234/Task4/README.md) |
| Internal I²C | BMI270 → M5Stick-S3 | The integrated IMU provides three-axis acceleration and three-axis angular velocity measurements for motion-based aiming and strike detection. | [Module 8 – Second Game Prototype](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module08) |
| USB Serial | M5Stick-S3 → Computer | Wired transmission of motion data through a USB data cable to the local software bridge. | [Module 8 – Firmware](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module08/firmware) |
| Direct Wi-Fi / TCP | M5Stick-S3 ↔ Computer | The computer connects to the controller's MotionPool-S3 access point and receives motion data through TCP. | [Module 8 – Second Game Prototype](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module08) |
| WebSocket | Local communication bridge ↔ Browser | Transfers controller data and control information to the interactive 3D game. | [Module 8 – Second Game Prototype](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module08) |
| ESP-NOW | M5Stick-S3 → ESP32 MiniKit | Wireless sensor data transmission used in the wider team hardware architecture. | [Module 8 – Final Team Project](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/main/Module08/README.md) |
| HUB75 parallel RGB | ESP32 MiniKit → LED matrix | Physical visual feedback for striking status and score. The panel uses an external 5 V / 4 A rated power supply. Consult the final project for the actual wiring and driver configuration. | [Module 8 – Final Team Project](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/main/Module08/README.md) |

Module 2 also included a [survey of SPI and other buses](https://github.com/LudwigMo/sensorik-aktorik-portfolio/blob/main/Module02/bus-comparison.md). The bench tests documented here used I²C and an ESP32 logic capture setup.

## Related Project – Motion Pool

Motion Pool is our final project for Sensorik & Aktorik. We developed a motion-controlled 3D Chinese Eight-Ball game that combines physical motion sensing, interactive software, wireless communication, and LED feedback.

### Sensors and Actuators

| Component | Function |
| --- | --- |
| BMI270 Accelerometer | Strike detection and shot intensity estimation |
| BMI270 Gyroscope | Aiming direction control |
| HUB75 RGB LED Matrix | Physical strike status and score display |

### Project Documentation

- [Personal Module 08 Portfolio](../Module08/README.md)
- [Final Team Project – Four Members](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/main/Module08/README.md)
- [Second Game Prototype – Haocheng Feng and me](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module08)
- [Game Demonstration](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module08/docs/evidence/motion-pool-walkthrough.mp4)

The direct USB and Wi-Fi game prototype and the wider team hardware architecture are documented separately. The power supply rating of 5 V / 4 A represents its rated output capacity, not the measured operating current of the LED panel.

## Related Project – XJTU-SY Bearing Monitoring

For Diagnostics and Predictive Maintenance, our team analyzed existing run-to-failure bearing vibration recordings from the XJTU-SY dataset. The selected runs provide horizontal and vertical vibration sampled at 25.6 kHz in 1.28 s recordings. The test rig and its acquisition equipment belong to the source dataset.

[Bearing monitoring repository](https://github.com/HaochengFeng1217/DPM_xjtu_sy_bearing_monitoring) · [Data and features](https://github.com/HaochengFeng1217/DPM_xjtu_sy_bearing_monitoring/blob/main/docs/01_data_and_features.md)

For Diagnostics and Predictive Maintenance, our team analyzed existing run-to-failure bearing vibration recordings from the XJTU-SY dataset. The selected runs provide horizontal and vertical vibration sampled at 25.6 kHz in 1.28 s recordings. The test rig and its acquisition equipment belong to the source dataset. [Bearing monitoring repository](https://github.com/HaochengFeng1217/DPM_xjtu_sy_bearing_monitoring) · [Data and features](https://github.com/HaochengFeng1217/DPM_xjtu_sy_bearing_monitoring/blob/main/docs/01_data_and_features.md)
