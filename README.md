# 6gend-rf-db-3

IQ Backscatter RF Daughter Board for the END Platform
Part of the **AMBIENT-6G Energy Neutral Device (END) Platform**.
https://github.com/AMBIENT-6G/END-Platform

## Overview

The **6gend-rf-db-3** is an advanced RF daughter board for the END Platform that enables **IQ backscatter communication** through independent control of the in-phase (I) and quadrature (Q) reflection components.

Unlike conventional binary backscatter transmitters that switch between two discrete load states, the 6gend-rf-db-3 synthesizes complex reflection coefficients using two independently controlled variable impedance branches. A quadrature hybrid coupler generates orthogonal signal components, allowing arbitrary modulation states to be created within the IQ plane.

An optional frequency-shifting stage enables out-of-band backscatter operation, reducing self-interference and improving signal isolation from the incident carrier. This architecture is intended for research into spectrally efficient, ultra-low-power, and energy-neutral wireless communication systems.

## Features

- IQ backscatter modulation architecture
- Independent control of in-phase (I) and quadrature (Q) reflection components
- Dual-channel DAC-controlled impedance synthesis
- Quadrature signal generation using a 90° hybrid coupler
- Arbitrary complex reflection coefficient generation
- Frequency-shifted backscatter support
- Optional out-of-band operation
- SPI control interface
- On-board antenna option
- SMA antenna connector
- END Platform compatible connector interface
- Suitable for advanced backscatter communication research

## Board Image

![Picture of the PCB design in KiCAD](6gend-rf-db-3.png)

## Hardware Architecture

### IQ Reflection Generator

The core of the design consists of two independently controlled reflection branches. Each branch contains a programmable impedance network whose reflection coefficient can be adjusted through an analog control voltage.

The incoming RF signal is divided into two orthogonal signal paths which are independently controlled and subsequently recombined, enabling generation of complex reflection coefficients.

### Quadrature Hybrid

A **PD0810J5050S2HF** quadrature hybrid coupler splits the incident carrier into two paths with a 90° phase difference.

- One path forms the in-phase (I) component
- One path forms the quadrature (Q) component

By independently controlling both paths, the system can synthesize arbitrary IQ states within the reflection coefficient plane.

### Variable Impedance Control

A **DAC082S085CISD** dual-channel DAC generates two independent analog control voltages:

- DAC Channel A controls the I-path reflection branch
- DAC Channel B controls the Q-path reflection branch

The DAC is configured through an SPI interface consisting of:

- MOSI
- SCK
- CS

A precision reference voltage is generated using an **AZ431LANTR-G1** shunt reference circuit. The resulting stable reference voltage improves repeatability and allows accurate control of the reflection coefficients.

This architecture enables software-defined adjustment of reflected signal amplitude and phase.

### Reflection Modulators

The variable reflection network consists of two independently controlled **SAV-551+** based impedance branches.

The quadrature hybrid generates two orthogonal RF components which are presented to the two reflection branches:

- Q1 controls the in-phase component
- Q2 controls the quadrature component

By controlling both reflection amplitudes simultaneously, arbitrary complex reflection coefficients can be generated.

Potential modulation schemes include:

- BPSK
- QPSK
- 8PSK
- Higher-order phase constellations
- Custom IQ constellations

The achievable constellation quality depends on impedance calibration, operating frequency, and antenna matching.

### Frequency-Shifted Backscatter

An optional **ADG901BCPZ** RF switch enables frequency-shifted backscatter operation.

When driven by a periodic digital signal, the switch modulates the reflected carrier and generates spectral images at defined frequency offsets from the incident carrier. This shifts the backscatter response away from the carrier frequency and enables out-of-band operation.

## Connector Pinout

The board interfaces with the END Platform using the standard RF daughter board connector.

| Pin | Function |
|------|----------|
| 1 | IO1 (ADG901 Control) |
| 2 | NC |
| 3 | NC |
| 4 | NC |
| 5 | GND |
| 6 | VCC |
| 7 | CS |
| 8 | MOSI |
| 9 | NC |
| 10 | SCK |
| 11 | GND |
| 12 | VBAT |

## Design Status

**Status: Prototype Validation**

The hardware has been:

- Designed
- Manufactured
- Assembled
- Validated as an IQ backscatter front-end

The architecture serves as a research platform for advanced spectrally efficient backscatter communication systems.

## License

### CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S-2.0)

This project is released under the **CERN Open Hardware Licence Version 2 - Strongly Reciprocal**.

You may:

- Study the design
- Modify the design
- Manufacture the design
- Distribute the design

provided that derivative hardware designs remain available under the same license.

A copy of the license can be obtained from:

https://cern-ohl.web.cern.ch/

## Citation

If you use this design in academic work, please cite:

> 6gend-rf-db-3: IQ Backscatter RF Daughter Board for the END Platform,  
> DRAMCO Research Group, KU Leuven.

## Contact

**DRAMCO Research Group**  
KU Leuven – Ghent Campus  
Gebroeders De Smetstraat 1  
9000 Ghent  
Belgium

END Platform Repository:  
https://github.com/AMBIENT-6G/END-Platform