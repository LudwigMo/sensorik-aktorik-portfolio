# Module 1 – Foundations, Measurement and the Sensor Chain

In this module, we explored basic electronic circuits, digital input and output, button debouncing, serial plotting, ADC resolution, and sensor measurements using an ESP32.

Zhenning Yu and Haocheng Feng completed this module together. The complete experimental documentation, firmware, photographs, and measurement data are available in our [shared Module 01 portfolio](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module01).

We completed Tasks 1–4 according to the instructor-requested scope. Task 5 filtering was not performed in this module.

## Learning Goals

### LG1 – Transduction

Explain how a sensor converts a physical quantity into an electrical signal and how this signal is processed in a sensor chain.

**Evidence:** [Task 4](#task-4-ldr-voltage-divider)

### LG2 – Measurement Vocabulary

Understand measurement error, uncertainty, accuracy, precision, resolution, range, and sensitivity.

**Evidence:** [Task 3](#task-3-potentiometer-adc), [Task 4](#task-4-ldr-voltage-divider)

### LG3 – Digital Signal Chain

Understand signal conditioning, sampling, quantization, and analog-to-digital conversion.

**Evidence:** [Task 2](#task-2-serial-plotting), [Task 3](#task-3-potentiometer-adc), [Task 4](#task-4-ldr-voltage-divider)

### LG4 – Digital I/O

Control a resistor-limited LED and read a button using a pull-up resistor and software debouncing.

**Evidence:** [Task 1](#task-1-led-button-and-debounce)

### LG5 – Serial Tools

Use the Arduino IDE, Serial Monitor, and Serial Plotter to inspect and visualize measurement data.

**Evidence:** [Task 1](#task-1-led-button-and-debounce), [Task 2](#task-2-serial-plotting)

### LG6 – ADC and Filtering

Investigate ADC resolution, calculate the nominal quantization step, and measure an LDR under different lighting conditions.

**Evidence:** [Task 3](#task-3-potentiometer-adc), [Task 4](#task-4-ldr-voltage-divider)

This learning goal was partially covered because Task 5 filtering was outside the required scope of this module.

---

## Task 1: LED, Button and Debounce

**Proves:** [LG4](#lg4-digital-io), [LG5](#lg5-serial-tools)

We connected an LED and a push button to an ESP32. We used an internal pull-up resistor to define the button's released state and implemented software debouncing to reduce unwanted switching caused by mechanical contact bounce.

### Wiring

| **Component** | **Signal** | **ESP32 connection** |
|---|---|---|
| LED | Output | GPIO18 |
| LED | Series resistor | 220–330 Ω |
| LED | Cathode | GND |
| Push button | Input | GPIO19 |
| Push button | Ground | GND |

We configured the button with `INPUT_PULLUP`.

| **Button condition** | **Digital state** |
|---|---|
| Released | HIGH |
| Pressed | LOW |

### Software Debouncing

We implemented a debounce interval of 30 ms using `millis()`. The firmware accepted a new button state only after the raw input remained unchanged for at least 30 ms.

We recorded both raw and debounced button-press counts in the Serial Monitor.

**Result:** Each accepted button press toggled the LED between ON and OFF. The raw and debounced counters allowed us to compare unprocessed and accepted button events.

The recorded counters were cumulative rather than an isolated ten-press experiment. Hardware debouncing and independent LED current measurements were not performed.

**Portfolio evidence:**

- [Initial LED and Blink experiment](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module01/led-blink)
- [Task 1 experiment record](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module01/button-debounce)
- [Firmware](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module01/button-debounce/button-debounce.ino)
- [Recorded serial data](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module01/button-debounce/observed-serial.csv)

## Task 2: Serial Plotting

**Proves:** [LG3](#lg3-digital-signal-chain), [LG5](#lg5-serial-tools)

We used the Arduino Serial Monitor and Serial Plotter to observe digital signals from the button and LED experiment.

### Signal Visualization

We visualized three signals:

- Raw button input
- Debounced button state
- LED command state

We compared the raw input with the accepted button state and observed how the LED responded to button presses.

**Result:** The Serial Plotter displayed the relationship between the button input, debounced state, and LED output.

The sampling interval of the recorded plot was insufficient to resolve fast mechanical contact bounce.

**Portfolio evidence:**

- [Task 2 experiment record](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module01/serial-plotter)
- [Firmware](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module01/serial-plotter/serial-plotter.ino)
- [Captured button-transition plot](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module01/serial-plotter/button-traces.png)

## Task 3: Potentiometer ADC

**Proves:** [LG2](#lg2-measurement-vocabulary), [LG3](#lg3-digital-signal-chain), [LG6](#lg6-adc-and-filtering)

We connected a potentiometer to the ESP32 and investigated how analog input voltages are converted into digital ADC values.

### ADC Resolution

We compared 10-bit and 12-bit ADC configurations by adjusting the potentiometer and observing the digital readings.

| **Parameter** | **10-bit ADC** | **12-bit ADC** |
|---|---:|---:|
| Quantization levels | 1024 | 4096 |
| Minimum ADC code | 0 | 0 |
| Maximum ADC code | 1023 | 4095 |
| Assumed voltage span | 3.3 V | 3.3 V |
| Nominal quantization step | 3.22 mV | 0.81 mV |

We calculated the nominal quantization step using:

`Quantization step = Voltage span / 2^N`

where `N` is the ADC resolution in bits.

### Measurement Observations

We recorded ADC values while adjusting the potentiometer and compared stationary readings at different resolutions.

Some measurement attempts were interrupted and subsequently repeated.

**Result:** The 12-bit ADC provided four times as many quantization levels as the 10-bit ADC. A higher resolution allows smaller nominal voltage steps but does not necessarily improve measurement accuracy.

We did not independently verify the input voltage with a multimeter. The calculated quantization steps are based on an assumed ideal 3.3 V span rather than a calibrated ADC voltage range.

**Portfolio evidence:**

- [Task 3 experiment record](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module01/potentiometer-adc)
- [Firmware](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module01/potentiometer-adc/potentiometer-adc.ino)
- [12-bit measurement records](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module01/potentiometer-adc/run12-2026-10-25-02)
- [10-bit stationary measurements](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module01/potentiometer-adc/run10-2026-10-25-01)
- [Repeated 10-bit measurements](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module01/potentiometer-adc/run10-2026-10-25-02)

## Task 4: LDR Voltage Divider

**Proves:** [LG1](#lg1-transduction), [LG2](#lg2-measurement-vocabulary), [LG3](#lg3-digital-signal-chain), [LG6](#lg6-adc-and-filtering)

We used a light-dependent resistor (LDR) and a fixed resistor to construct a voltage divider. We measured the divider output with the ESP32 ADC under different lighting conditions.

### Wiring

| **Component** | **Signal** | **Connection** |
|---|---|---|
| LDR | Supply side | 3V3 |
| LDR | Measurement side | GPIO34 |
| 10 kΩ resistor | Measurement side | GPIO34 |
| 10 kΩ resistor | Ground side | GND |

The voltage-divider circuit was:

`3V3 → LDR → GPIO34 → 10 kΩ → GND`

### Sensor Chain

The experiment demonstrated the following sensor chain:

`Light → LDR resistance → Divider voltage → ADC code → Serial output`

As the light intensity increased, the LDR resistance decreased and the measured ADC value increased.

### Measurement Results

We recorded 120 readings across 12 trials under different lighting conditions.

| **Lighting condition** | **Observed ADC range** |
|---|---:|
| Darkness after improved covering | 0 |
| Shade | 1163–1187 |
| Room light | 3394–3445 |
| Flashlight illumination | 3715–3779 |

After removing the additional light source or covering, the room-light readings returned to a similar range.

**Result:** The ADC readings increased with stronger illumination. Repeated measurements also demonstrated the importance of consistent experimental conditions.

### Resistance Estimation

We used the voltage-divider relationship to estimate the LDR resistance:

`R_LDR = R_fixed × (V_supply / V_out − 1)`

Using an estimated output voltage of 1.089 V, an assumed supply voltage of 3.3 V, and a nominal fixed resistance of 10 kΩ, we obtained an approximate LDR resistance of 20.3 kΩ.

### Measurement Limitations

The lighting conditions were qualitative and were not measured in lux. The ADC voltage estimates were not independently verified with a multimeter.

We did not measure the LDR's temperature coefficient or response time.

**Portfolio evidence:**

- [Task 4 experiment record](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module01/ldr-divider)
- [Firmware](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module01/ldr-divider/ldr-divider.ino)
- [Hardware setup](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module01/ldr-divider/wiring.jpg)
- [Complete measurement data](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module01/ldr-divider/measurements/readings.csv)

## Supplementary Documentation

We added supplementary theoretical documentation covering measurement vocabulary, quantization, sampling, and aliasing.

These notes complement the practical experiments but do not represent additional hardware experiments performed in Module 1.

- [Measurement Vocabulary, Quantization, Sampling and Aliasing](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module01/measurement-and-sampling-notes.md)

## Study log

- **Task 1.** We controlled an LED using a push button and implemented a 30 ms software debounce. We learned how internal pull-up resistors define digital input states and how debouncing improves input reliability.
- **Task 2.** We used the Serial Monitor and Serial Plotter to visualize digital signals and compare raw button inputs with debounced states. We also recognized the limitations of the recorded sampling interval.
- **Task 3.** We compared 10-bit and 12-bit ADC configurations and calculated their nominal quantization steps. We learned that resolution and measurement accuracy are different concepts.
- **Task 4.** We constructed an LDR voltage divider and recorded 120 readings under different lighting conditions. We investigated the complete sensor chain and estimated the LDR resistance. With another hour, we would independently verify the voltages and resistance values using a multimeter.
