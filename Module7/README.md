
# Module 7 · Task 2 – Distance-Controlled Servo

We used a VL53L0X time-of-flight sensor and an ESP32 to control an SG90 servo. We tested how hysteresis prevents repeated changes near a distance threshold and how a push button overrides the distance-based command.

## Hardware and wiring

| Component | Connection |
|---|---|
| M5Stack ToF (VL53L0X) | SDA → GPIO21, SCL → GPIO22, 5 V and GND |
| SG90 servo | Signal → GPIO18, 5 V and common GND |
| Push button | Between GPIO19 and GND, configured with `INPUT_PULLUP` |

## Control logic

- At **30 cm or closer**, we command **120°**.
- At **35 cm or farther**, we command **60°**.
- Between **30 and 35 cm**, we keep the previous command. This creates a **5 cm hysteresis band**.
- Pressing the button overrides the distance rule and commands **60°**. An invalid distance reading also returns the command to **60°**.

## Results

### Single threshold and hysteresis

We printed the angle calculated with a single 30 cm threshold alongside the hysteresis command. The program sent the hysteresis command to the servo.

| Measured distance | Single-threshold calculation | Hysteresis command |
|---:|---:|---:|
| 29.1 cm | 120° | 120° |
| 32.0 cm | 60° | 120° |
| 28.0 cm | 120° | 120° |
| 31.1 cm | 60° | 120° |
| 31.3 cm | 60° | 120° |
| 28.7 cm | 120° | 120° |

The single-threshold calculation switched four times as the distance crossed 30 cm. The hysteresis command stayed at 120° throughout this sequence.

We also recorded **31.7 cm** in both directions. When we moved the target away from **29.9 cm**, the command stayed at **120°**. When we moved it closer from **36.5 cm**, the command stayed at **60°**. This confirmed that the command inside the hysteresis band depends on the previous state.

### Button interlock

We kept the target at approximately **25 cm** and tested the button.

| Button state | Serial output |
|---|---|
| Before pressing | 25.3 cm, target 120° |
| Pressed | `Interlock active`, target 60° |
| Released | 25.4 cm, target 120° |

The button temporarily overrode the distance-based command. In an earlier run, we also observed `Invalid distance` messages, which caused the program to return the target angle to 60°.

## Reproduce the test

Open a terminal in the `Module7` folder. Upload the program and then open the serial monitor.

```powershell
pio run -t upload
pio device monitor -b 115200
```

Move a target back and forth across 30 cm while keeping it below 35 cm to compare both calculations. Then hold the target at approximately 25 cm and press and release the button to test the interlock.
