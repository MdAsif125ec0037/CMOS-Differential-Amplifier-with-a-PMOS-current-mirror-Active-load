# CMOS-Differential-Amplifier-with-a-PMOS-current-mirror-Active-load
## Overview
This repository focuses on complete  design , analysis and simulation of a CMOS differential amplifier using NMOS differential input pair and PMOS current-mirror active load .The circuit is designed and simulated using LTspice with level 1 model .The project includes transistor-level design ,hand calculations and verification through LTspice simulations.
## Features
- NMOS differential input stage
- PMOS current-mirror active load
- NMOS tail current source for biasing
- DC Operating Point
- DC Sweep
- Transient response analysis
- AC analysis
- Differential mode gain (Ad) analysis
- Common mode gain (Acm) analysis
- Common mode rejection ratio (CMRR) calculation
- Bandwidth evaluation
- Complete theoretical analysis
- LTspice based SPICE simulation
## Design Specifications
| Parameter | Value |
| --- | --- |
|Technology| Generic CMOS,SPICE level 1|
|Supply Voltage|3.3V|
|Bias Voltage|1V|
|Tail Bias Current|54.64uA|
|NMOS Dimensions(W/L)|10um/1um|
|PMOS Dimensions(W/L)|30um/1um|
## Simulated Performance
| Parameter | Result|
| --- | --- |
|Quiescent Branch Current|27.32uA|
|Differential mode gain (Ad)|~47.77dB|
|3dB Bandwidth|170.23kHz|
|Common mode Gain (Acm)|~-53.62dB|
|CMRR|~101.39dB|
|Output Swing|2.3Vpp|
# Ansalysis Performed
## DC Analysis
- Operating Point
- Output Swing
## AC analysis
- Differential Gain
- Common Mode Gain
- Frequency response
- Bandwidth evaluation
## Theory Verified
The parameters given below were verified using simulation:
- Quiescent Branch Current
- Differential mode Gain
- Common mode Gain
- 3dB Bandwidth
- CMRR
- Output Swing
## Theoretical validation
Proper hand calculations were performed before simulation .The simulated results were in good agreement with theoretical results validating design methodology and theoretical analysis.
| Parameter | Theoretical| Simulation | Error |
| --- | --- | --- | --- |
|Quiescent Branch Current|27uA|27.32uA|<2%|
|Differential mode Gain|47.45dB|47.77dB|<1%|
|Common mode Gain|-53.49dB|-53.62dB|<1%|
|CMRR|100.94dB|101.39dB|<1%|
|3dB Bandwidth|171.89kHz|170.23kHz|<1%|
|Output Swing|2.29Vpp|2.30Vpp|<1%|
## Software Used
.LTspice



