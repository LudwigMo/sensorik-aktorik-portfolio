# Module 3 – Sensor Characterization and Calibration

**Zhenning Yu**  
HSBI · Sensorik und Aktorik · WS 2026/27

[Personal Portfolio](../README.md) · [Shared Experiment Records](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module03) · [Personal Reflection](../Reflections/ref03.md)

## Overview

In this module, we studied sensor characteristics, calibration, noise, and filtering using an LDR, a DS18B20 temperature sensor, and an ESP32 ADC measurement chain.

This page connects my personal portfolio to our joint Module 3 work with **Haocheng Feng**. The detailed procedures, code, measurements, plots, and limitations are maintained in the shared repository.

**Shared documentation:**  
[Module 03 – Sensor Characterization and Calibration](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module03)

## Learning Goals

| Learning goal | Linked evidence | Scope |
| --- | --- | --- |
| **LG1 — Static characteristics:** Describe transfer functions, offset, sensitivity, span, linearity, hysteresis, repeatability, and resolution. | [LDR characterization](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ldr-characterization/README.md), [DS18B20 characterization](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ds18b20/README.md), and [LDR hysteresis](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ldr-hysteresis/README.md). | Recorded examples support several characteristics; controlled comparisons remain incomplete. |
| **LG2 — Dynamics:** Explain response time, time constant, bandwidth, and self-heating. | [DS18B20 thermal-response measurements](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ds18b20/README.md). | Water and air response estimates depend on the experimental conditions. Self-heating and frequency response were not measured. |
| **LG3 — Calibration:** Perform a two-point calibration and validate it at an independent third point. | [ADC-chain calibration](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/adc-calibration/README.md) and [LDR calibration](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ldr-calibration/README.md). | Demonstrated for the ADC chain. Fresh LDR validation and reference-based DS18B20 correction remain pending. |
| **LG4 — Filtering:** Quantify noise and explain the trade-off between smoothing and latency. | [Noise and filtering](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/noise-and-filtering/README.md). | Filter comparisons and decision hysteresis are documented for the recorded traces. |
| **LG5 — Uncertainty:** Identify uncertainty contributions and state the limitations of a measurement. | [ADC calibration and uncertainty discussion](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/adc-calibration/README.md). | Individual contributions and limitations are discussed; a combined numerical uncertainty budget remains pending. |

## Shared Experiment Records

| Task | Work documented | Evidence |
| --- | --- | --- |
| **Task 1 — LDR characterization** | Measurements at six distances, power-law and linear model comparisons, residuals, and a separate repeatability dataset. | [LDR characterization report](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ldr-characterization/README.md) |
| **Task 2 — DS18B20 characterization** | Resolution and repeatability observations, together with temperature-response measurements in water and air. | [DS18B20 report](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ds18b20/README.md) |
| **Task 3a — ADC-chain calibration** | Two-point calibration and validation at a fresh third voltage. | [ADC calibration report](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/adc-calibration/README.md) |
| **Task 3b — LDR calibration** | Comparison of power-law and linear models using an existing point excluded from the fit. | [LDR calibration report](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ldr-calibration/README.md) |
| **Task 4 — Hysteresis and repeatability** | Paired LDR card sweeps and discussion of lag, light history, and repeatability. | [LDR hysteresis report](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ldr-hysteresis/README.md) |
| **Task 5 — Noise and filtering** | Raw noise statistics, moving-average, median and EMA comparisons, step delays, and threshold decisions. | [Noise and filtering report](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/noise-and-filtering/README.md) |

## Selected Results

The following results come from our shared experiment records.

- **ADC calibration:** At the fresh **1.207 V** reference point, custom correction reduced the residual from **+21.72 mV** to **+3.05 mV**. This demonstrates improvement at that point, not a complete accuracy guarantee across the ADC range.
- **Thermal response:** The recorded setup supported an approximate time constant of **10 s in water** and a conditional, model-based estimate of **140–160 s in air**. These values depend on probe placement, transfer timing, and environmental conditions.
- **Filter latency:** Potentiometer Run 4 showed relative 50%-crossing delays of **20 ms for MA5**, **20 ms for median5**, and **40 ms for EMA**.
- **Decision hysteresis:** On the same LDR trace, the single-threshold decision switched **five times**, while the hysteresis decision switched **once**. A complete return/reset cycle was not captured.

## Personal Learning

I learned to distinguish resolution, accuracy, and repeatability. A sensor can display small changes without providing the same level of absolute accuracy.

The ADC calibration example helped me understand why a correction must be checked at an independent point. I also learned that the reference instrument must be suitable for the accuracy being evaluated.

The filtering records showed me that smoother data comes with a delay. I now distinguish filtering the measured signal from applying hysteresis to a decision: these methods solve different problems.

I also explored whether the PCW03A multimeter and its temperature probe could serve as a reference. This helped me understand why a temperature reading can be useful for rough comparison without being suitable for precise DS18B20 calibration.

## Study Log and Verification

The shared study log records references, questions, calculation checks, unsuccessful attempts, and limitations:

[Shared Study Log](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/README.md#study-log)

AI-assisted explanations and calculations should be checked against instrument specifications and saved measurements. In particular, a fitted curve, a smooth trace, or agreement between two instruments does not by itself establish measurement accuracy.

## Limitations and Remaining Work

The shared documentation identifies the following open points:

- Fresh independent validation of the LDR calibration.
- Reference-based DS18B20 temperature correction.
- Controlled comparisons of LDR sweep speed and settling time.
- A complete hysteresis return/reset recording.
- A combined numerical uncertainty budget.
- Documented peer validation and agreed-learning notes.

These limitations are retained so that the portfolio distinguishes recorded evidence from work still to be completed.

[Shared Completion Checklist](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/completion-checklist.md)

## Personal Reflection

My individual reflection discusses what I learned, the difficulties I encountered, and how I evaluated AI assistance:

[Reflection 03](../Reflections/ref03.md)

## Collaboration and Attribution

**Joint module work:** Zhenning Yu and Haocheng Feng.  
**Shared experiment documentation:** Hosted in Haocheng Feng's repository.  
**Personal learning summary and reflection:** Maintained in my own portfolio.

The linked records document the shared work; this page does not assign individual ownership of experimental steps where that division was not recorded.
