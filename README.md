
<h1 align="center">Frequency Response Circuit Simulation</h1>

<p align="center">
  Analog Electronics, Amplifier Analysis and Circuit Simulation
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Proteus-Simulation-007ACC?style=flat-square">
  <img src="https://img.shields.io/badge/BJT-Amplifier-15803D?style=flat-square">
  <img src="https://img.shields.io/badge/MOSFET-Analog_Circuit-E16737?style=flat-square">
  <img src="https://img.shields.io/badge/HCMUT-Academic_Project-0055A4?style=flat-square">
</p>

## Overview

An analog electronics project focusing on frequency response analysis of BJT and MOSFET amplifier circuits.

The project combines theoretical calculations, small-signal modeling, and Proteus simulation to evaluate amplifier characteristics.

## Key Features

- BJT and MOSFET amplifier analysis
- DC bias point analysis
- Small-signal equivalent circuits
- Low-frequency and high-frequency response
- Cutoff frequency calculation
- Input and output impedance analysis
- Voltage gain and waveform distortion analysis
- Theoretical and simulation comparison

## Circuit Design

### Two-Stage BJT Amplifier

![BJT Amplifier](assets/images/bjt-amplifier.png)

### DC Bias Analysis

![DC Bias](assets/images/dc-bias.png)

## Simulation Results

### Waveform Distortion

| Undistorted Output (90 mV) | Distorted Output (95 mV) |
| :---: | :---: |
| ![Undistorted](assets/images/undistorted-output.png) | ![Distorted](assets/images/distorted-output.png) |

### Voltage Gain

| Input: 5 mV | Input: 75 mV |
| :---: | :---: |
| ![Gain 5mV](assets/images/gain-5mv.png) | ![Gain 75mV](assets/images/gain-75mv.png) |

### Impedance Analysis

| Input Impedance | Output Impedance |
| :---: | :---: |
| ![Input Impedance](assets/images/input-impedance.png) | ![Output Impedance](assets/images/output-impedance.png) |

## Performance Evaluation

| Parameter | Theoretical | Simulation | Error |
| :--- | ---: | ---: | ---: |
| Voltage Gain | -29.58 | -30.35 | 2.6% |
| Input Impedance | 8.601 kΩ | 8.988 kΩ | 4.5% |
| Output Impedance | 77.94 Ω | 122.08 Ω | 56.63% |

The simulated voltage gain closely matches the theoretical calculation, while output impedance shows a significant deviation requiring further investigation.

## Tools

| Software | Purpose |
| :--- | :--- |
| Proteus | Circuit design and simulation |
| Virtual Oscilloscope | Signal and waveform analysis |
| Virtual Multimeter | DC bias measurements |
| Microsoft Word | Technical documentation |

## Project Files

- `simulation/` — Proteus simulation projects
- `docs/` — Technical report
- `assets/images/` — Circuit schematics and simulation results

---

<p align="center">
  Nguyen Minh Thanh
</p>
