# Analog Signal Band Analyzer (`DC – 5 kHz`)

A hardware-level **Analog Frequency Band Analyzer** designed and verified in **LTspice** and implemented on a 2-layer PCB in **KiCad** (`REV A`). The system classifies continuous analog input signals spanning **DC to 5 kHz** (`1 Vpp`, `0 V` center) into three discrete frequency bands (**LOW**, **MID**, and **HIGH**) and encodes the dominant frequency band into an analog DC voltage level (`1 V`, `2 V`, or `3 V`) for direct reading by a microcontroller ADC.

---

## Table of Contents
1. [System Overview](#system-overview)
2. [Signal Processing Architecture](#signal-processing-architecture)
3. [Frequency Bands & ADC Encoding](#frequency-bands--adc-encoding)
4. [Hardware & PCB Specifications](#hardware--pcb-specifications)
5. [Connector Pinouts](#connector-pinouts)
6. [Bill of Materials (BOM Summary)](#bill-of-materials-bom-summary)
7. [Repository Structure](#repository-structure)
8. [Bench Testing & Verification](#bench-testing--verification)

---

## System Overview

Instead of relying on Fast Fourier Transforms (FFT) or digital signal processing (DSP) overhead, this board performs real-time spectral classification entirely in the analog domain:

* **Input Conditioning & Bandwidth Limiting:** Accepts a DC-coupled `1 Vpp` (`0 V` centered) signal and shifts/buffers it around a `2.50 V` mid-rail reference while limiting the input bandwidth to `5 kHz`
* **Parallel Active Filtering:** Splits the conditioned signal across three active filter channels covering **LOW** (`DC – 500 Hz`), **MID** (`500 Hz – 2 kHz`), and **HIGH** (`2 kHz – 5 kHz`)
* **Envelope Extraction:** Uses precision half-wave rectifiers (`1N4148W`) with `47 ms` release time constants to extract the peak amplitude envelope of each band (`ENV_L`, `ENV_M`, `ENV_H`)
* **Analog Winner-Take-All & Encoding:** Compares the three envelopes using dual high-speed comparators (`MCP6562`) and routes a ratiometric voltage reference (`1 V`, `2 V`, or `3 V`) through a triple 2-channel analog multiplexer (`CD74HC4053`) to the `ADC OUT` terminal[cite: 1, 2]

---

## Signal Processing Architecture

```text
                 +-------------------+     +-----------------------+
J1 (SIGNAL IN) ->| 2.50V Mid-Rail    |---->| 5 kHz Input Limiter   |
1 Vpp / 0V Ctr   | Bias & Buffer     |     | (Anti-Aliasing / BW)  |
                 +-------------------+     +-----------+-----------+
                                                       |
                 +-------------------------------------+-------------------------------------+
                 |                                     |                                     |
                 v                                     v                                     v
      +---------------------+               +---------------------+               +---------------------+
      |  2nd-Order Low-Pass |               |      Band-Pass      |               | 2nd-Order High-Pass |
      |    (DC - 500 Hz)    |               |   (500 Hz - 2 kHz)  |               |     (2 - 5 kHz)     |
      +----------+----------+               +----------+----------+               +----------+----------+
                 |                                     |                                     |
                 v                                     v                                     v
      +---------------------+               +---------------------+               +---------------------+
      | Precision Rectifier |               | Precision Rectifier |               | Precision Rectifier |
      |   (47 ms release)   |               |   (47 ms release)   |               |   (47 ms release)   |
      +----------+----------+               +----------+----------+               +----------+----------+
                 | (ENV_L)                             | (ENV_M)                             | (ENV_H)
                 +------------------+------------------+                                     |
                                    |                                                        |
                                    v                                                        |
                         +---------------------+                                             |
                         | Comparator Stage 1  |                                             |
                         |  (ENV_M > ENV_L ?)  |                                             |
                         +----------+----------+                                             |
                                    | (LM_MAX / SEL_M)                                       |
                                    +---------------------------+----------------------------+
                                                                |
                                                                v
                                                     +---------------------+
                                                     | Comparator Stage 2  |
                                                     | (ENV_H > LM_MAX ?)  |
                                                     +----------+----------+
                                                                | (SEL_H)
                                                                v
                                                     +---------------------+     +-------------------+
                                                     | Analog Mux & Coder  |---->|    ADC Driver     |-> J2 (ADC OUT)
                                                     | (CD74HC4053 Switch) |     | (100R / 100nF LP) |   1V / 2V / 3V
                                                     +---------------------+     +-------------------+