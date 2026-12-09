# Module 3 – Sensor Characterization and Calibration

**Zhenning Yu**  
HSBI · Sensorik und Aktorik · WS 2026/27

[Portfolio](../README.md) · [Shared Evidence](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module03) · [Reflection](../Reflections/ref03.md)

## Overview

We worked on this module together with **Haocheng Feng**. We explored sensor characterization, calibration, repeatability, noise, and filtering using an LDR, a DS18B20 temperature sensor, and an ESP32 ADC chain.

Our shared experiment records, programs, measurements, and plots are maintained in Haocheng Feng's repository. This README provides an overview and links the shared evidence to my personal portfolio.

**[Open our shared Module 03 documentation](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module03)**

## Learning Goals

### LG1 — Static characteristics

Describe transfer functions, offset, sensitivity, span, linearity, hysteresis, repeatability, and resolution.

Evidence:
- [Task 1 – LDR characterization](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ldr-characterization/README.md)
- [Task 2 – DS18B20 characterization](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ds18b20/README.md)
- [Task 4 – LDR hysteresis and repeatability](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ldr-hysteresis/README.md)

### LG2 — Dynamic characteristics

Describe response time, time constant, bandwidth, and self-heating.

Evidence:
- [Task 2 – DS18B20 thermal response in water and air](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ds18b20/README.md)

The recorded response estimates depend on the experimental conditions. Self-heating and frequency response were not measured.

### LG3 — Calibration

Perform a two-point calibration and validate it at an independent third point.

Evidence:
- [Task 3a – ADC-chain calibration](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/adc-calibration/README.md)
- [Task 3b – LDR calibration](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ldr-calibration/README.md)

Independent third-point validation is documented for the ADC chain. The LDR model was checked against an existing point excluded from the fit.

### LG4 — Filtering

Quantify noise, compare filters, and explain the trade-off between smoothing and latency.

Evidence:
- [Task 5 – Noise and filtering](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/noise-and-filtering/README.md)

### LG5 — Uncertainty

Identify uncertainty contributions and explain their influence on a measured value.

Evidence:
- [ADC-chain measurement limitations and uncertainty discussion](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/adc-calibration/README.md)

Individual contributions are discussed; a combined numerical uncertainty budget remains pending.

## Experiment Records

### Task 1 – LDR Characterization

We investigated how the LDR resistance changes with illumination. The shared documentation includes measurements at six distances, power-law and linear fits, residual plots, and a separate repeatability dataset.

[View Task 1 documentation](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ldr-characterization/README.md)

### Task 2 – DS18B20 Characterization

We explored resolution, repeatability, and thermal response. The recorded setup supported an approximate time constant of **10 s in water** and a conditional model-based estimate of **140–160 s in air**.

These estimates describe the recorded setup rather than universal sensor specifications.

[View Task 2 documentation](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ds18b20/README.md)

### Task 3 – Calibration and Validation

We examined calibration of the ADC chain and the LDR model.

For the ADC chain, correction reduced the residual at a fresh **1.207 V** reference point from **+21.72 mV** to **+3.05 mV**. For the LDR, power-law and linear models were compared using an existing point excluded from the fit.

- [Task 3a – ADC-chain calibration](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/adc-calibration/README.md)
- [Task 3b – LDR calibration](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ldr-calibration/README.md)

### Task 4 – Hysteresis and Repeatability

We recorded paired LDR card sweeps and considered whether differences could result from hysteresis, light history, or response lag. Controlled comparisons of sweep speed and settling time remain incomplete.

[View Task 4 documentation](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/ldr-hysteresis/README.md)

### Task 5 – Noise and Filtering

We compared a five-sample moving average, a five-sample median filter, and an exponential moving average.

On potentiometer Run 4, the relative 50%-crossing delays were **20 ms**, **20 ms**, and **40 ms**, respectively. On the same recorded LDR trace, a single-threshold decision switched **five times**, while a hysteresis decision switched **once**. The full return/reset cycle was not captured.

[View Task 5 documentation](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/noise-and-filtering/README.md)

## Study Log

Our shared study log contains references, questions, verification notes, unsuccessful attempts, and limitations.

[Open the shared study log](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/README.md#study-log)

My main takeaway is that resolution, accuracy, and repeatability describe different aspects of a measurement. Calibration needs independent validation, and filtering must be evaluated together with the delay it introduces.

## Scope and Limitations

The shared records retain the outstanding work, including fresh LDR validation, reference-based DS18B20 correction, controlled repeatability checks, a complete hysteresis return/reset cycle, and a combined uncertainty budget. Peer validation and agreed-learning notes remain unrecorded.

[View the shared completion checklist](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module03/completion-checklist.md)

## Personal Reflection

My personal reflection discusses my learning, difficulties, and evaluation of AI assistance.

[Read Reflection 03](../Reflections/ref03.md)

## Collaboration

This module was completed collaboratively by **Zhenning Yu** and **Haocheng Feng**, within the scope documented above.

The detailed experimental evidence is hosted in [Haocheng Feng's Module03 folder](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module03). My personal overview and reflection are maintained in my own portfolio.
