# Module 6 – LED Animation, Sound & Interactive Installations

In this module, we began by driving a 32 × 32 HUB75 RGB panel with an ESP32 MiniKit. We verified the display with a fixed test pattern, measured the panel's current at four brightness settings, and disconnected individual signals to observe how they affect the image.

## Learning Goals

### LG1 – HUB75 Panel Control

Drive a 32 × 32 HUB75 RGB panel from a microcontroller and verify the wiring, colour order, and pixel positions with a stable test pattern.

**Evidence:** [Task 1](#task-1-first-light-and-the-power-ceiling)

### LG2 – Current Measurement and Power Budgeting

Measure panel current at several brightness settings and determine how much margin remains on a 5 V, 4 A supply.

**Evidence:** [Task 1](#task-1-first-light-and-the-power-ceiling)

### LG3 – Row Scanning and Refresh

Explain 1/16 scanning and use signal-disconnection tests to investigate how the panel refreshes the image.

**Evidence:** [Task 1](#task-1-first-light-and-the-power-ceiling)

### LG4 – Non-blocking Animation and Sensor Input

Build a non-blocking breathing animation and use microphone and tilt readings to control the panel's brightness and colour.

**Evidence:** [Task 2](#task-2-breathe-and-listen)

### LG5 – Controller Architecture and Communication

Explain the roles of the M5Stick-S3 and the ESP32 MiniKit, and document how they exchange sensor values over UART.

**Evidence:** [Task 2](#task-2-breathe-and-listen)

### LG6 – Interactive Installation

Turn a one-sentence story hook into an interactive light toy and demonstrate how a tap changes the panel's colour.

**Evidence:** [Task 3](#task-3-tap-to-change-colour)

---

## Task 1: First Light and the Power Ceiling

**Proves:** [LG1](#lg1-hub75-panel-control), [LG2](#lg2-current-measurement-and-power-budgeting), [LG3](#lg3-row-scanning-and-refresh)

We connected the ESP32 MiniKit to the HUB75 panel using the worksheet's View B pin mapping. We powered the panel from a separate 5 V, 4 A supply and shared ground with the ESP32. We used PlatformIO and the ESP32-HUB75-MatrixPanel-DMA library.

We displayed red, green, blue, and white blocks in the four corners, with a white border and a diagonal line. Initially, the left border appeared beside the right border. We verified the offset using separate red and green lines at `x = 0` and `x = 31`, then set `mxconfig.clkphase = false`. After checking the edge columns again, we restored the white border.

**Result:** We observed one white border on each side, the four colours in their intended corners, and a continuous diagonal.

### Power Measurements

We set every pixel to white and tested four brightness settings. We measured the panel's supply current in series and measured voltage across the panel's power input. We estimated input power using `P = U × I`.

| **Brightness setting** | **Panel voltage** | **Panel current** | **Estimated input power** |
|---|---:|---:|---:|
| 25% (`64/255`) | 4.97 V | 0.36 A | 1.79 W |
| 50% (`128/255`) | 5.06 V | 0.66 A | 3.34 W |
| 75% (`191/255`) | 5.02 V | 0.91 A | 4.57 W |
| 100% (`255/255`) | 4.92 V | 1.25 A | 6.15 W |

At 100%, the panel drew 1.25 A, leaving 2.75 A of margin relative to the supply's 4 A rating. We observed stable full-white output at all four tested brightness settings. We selected 100% (`255/255`) as the highest stable brightness for our setup.

At `191/255`, we also measured 0.05 A for black, 0.50 A for red, 0.31 A for green, and 0.20 A for blue. After subtracting the black-screen current from each primary-colour reading, the three increases added up to 0.86 A. This matched the increase from black to white at the reported measurement resolution.

### Signal-Disconnection Tests

We displayed the same fixed pattern, disconnected one signal at a time, and reconnected it before moving to the next signal.

| **Signal** | **ESP32 pin** | **Observed result** |
|---|---|---|
| `R1` | GPIO25 | The upper-left red block went dark. White in the upper half turned cyan. |
| `R2` | GPIO14 (`TMS`) | The lower-right white block, border, and diagonal turned cyan in the lower half. |
| `A` | GPIO23 | The corner blocks showed alternating horizontal bands, and the diagonal broke into segments. |
| `CLK` | GPIO16 | The test pattern disappeared, and the panel appeared uniformly white. |
| `LAT` | GPIO4 | The upper red and green blocks disappeared. The lower blue and white blocks stretched vertically. |
| `OE` | GPIO15 (`TDO`) | The upper red and green blocks stretched downward, the lower corner blocks disappeared, and a white vertical line appeared. |

### How the Panel Scans

We use `CLK` to shift in RGB data, `LAT` to latch it, `A`–`D` to select a row group, and `OE` to control when the LEDs emit light. In 1/16 scanning, the controller cycles through 16 addresses. Each address selects two rows at once, one in each half of the panel. The refresh rate describes how often the complete image is redrawn. A phone camera can capture different parts of the scan at different times, so a steady-looking image can show bands or flicker in a recording. The `R1` and `R2` tests showed that the two halves receive separate red data.

**References**

- [ESP32-HUB75-MatrixPanel-DMA library](https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA)
- [Adafruit RGB LED Matrix Guide](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix)

**Portfolio evidence:**

- [PlatformIO project](./codes/task1-panel/)
- [Panel wiring photo](./pictures/task1-wiring.jpg)
- [Fixed test pattern after the clock-phase correction](./pictures/task1-test-pattern.jpg)
- [Voltage measurement at 25% brightness](./pictures/task1-voltage-25.jpg)

## Task 2: Breathe and Listen
**Proves:** [LG4](#lg4-non-blocking-animation-and-sensor-input), [LG5](#lg5-controller-architecture-and-communication)

We used two ESP32 boards. The M5Stick-S3 sampled sound with its microphone and read tilt from its IMU. The ESP32 MiniKit refreshed the HUB75 panel and ran the breathing animation using `millis()`.

We connected the Stick's `G1` (TX) to the MiniKit's `IO32` (RX) and shared ground. The Stick sent newline-terminated UART messages at 115200 baud. We mapped the microphone's RMS amplitude to `L 0–100` using a noise threshold and automatic gain control. We mapped X-axis acceleration to `H 0–255` for the panel's hue.

**Result:** The panel continued breathing in quiet conditions. When we tapped the table, it briefly became brighter and then returned to the breathing rhythm. We also verified on the Stick's serial monitor that `H` changed as we tilted the device.

**Portfolio evidence:**

- [Task 2 demonstration video](./pictures/task2-breathe-and-listen.mp4)
- [Task 2 README and firmware](./codes/task2-breathe/README.md)
- [Panel firmware](./codes/task2-breathe/panel/)
- [Stick firmware](./codes/task2-breathe/stick/)

## Task 3: Tap to Change Colour
**Proves:** [LG6](#lg6-interactive-installation)

We built a sound-controlled light toy using the Stick's microphone and the UART connection from Task 2. A tap advances the panel through blue, red, and green. The selected colour stays active while the panel continues breathing.

**Result:** We verified on the hardware that tapping the table changed the panel's colour. During testing, the panel initially brightened without changing colour. We fixed this by redrawing the panel when the selected colour changed.

**Portfolio evidence:**
- [Task 3 demonstration video](./pictures/task3-tap-to-change-colour.mp4)
- [Design note and demo video](./codes/task3-play/README.md)
- [Panel firmware](./codes/task3-play/panel/)

## Study log

- **Task 1.** We corrected a one-column display offset by changing the clock phase and verified the result with the four-corner pattern and white border. We measured 1.25 A at full white and maximum brightness, leaving 2.75 A of margin on the 4 A supply. The single-signal tests showed how separate RGB data lines affect the two halves and how losing a row-address or timing signal distorts the image.
- **Task 2.** We verified the breathing animation, then used UART to send sound levels from the Stick to the MiniKit. The panel brightened after a table tap and returned to its breathing rhythm.
- **Task 3.** We verified that tapping the table changed the panel's colour and that the panel continued breathing in the new colour. With another hour, we would test the thresholds in a noisier room.
