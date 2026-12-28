# CMOS-Differential-Amplifier-with-a-PMOS-current-mirror-Active-load
## Overview
This repository focuses on complete  design , analysis and simulation of a CMOS differential amplifier using NMOS differential input pair and PMOS current-mirror active load.The circuit is designed and simulated using LTspice with GF180 CMOS PDK.The project includes transistor-level design,hand calculations and verification through LTspice simulations.
## Features
.NMOS differential input stage
.PMOS current-mirror active load
.NMOS tail current source for biasing
.DC Operating Point
.DC Sweep
.Transient response analysis
.AC analysis
.Differential mode gain (Ad) analysis
.Common mode gain (Acm) analysis
.Common mode rejection ratio (CMRR) calculation
.Bandwidth evaluation
.Complete theoretical analysis
.LTspice based SPICE simulation
## Design Specifications
| Parameter | Value |
| --- | --- |
|Technology|GF180 CMOS|
|Supply Voltage|3.3V|
|Bias Voltage|1.5V|
|Tail Bias Current|300uA|
|NMOS Dimensions(W/L)|10um/1um|
|PMOS Dimensions(W/L)|30um/1um|
## Simulated Performance
| Parameter | Result|
| --- | --- |
|Quiescent Branch Current|150uA|
|Differential mode gain (Ad)|~41.58dB|
|3dB Bandwidth|14.925MHz|
|Common mode Gain (Acm)|-8.418dB|
|CMRR|~50dB|
|Output Swing|2.2Vpp|
# Ansalysis Performed
## DC Analysis
.Operating Point
.Output Swing
## AC analysis
.Differential Gain
.Common Mode Gain
.Frequency response
.Bandwidth evaluation
##Theory Verified
The parameters given below were verified using simulation:
.Quiescent Branch Current
.Differential mode Gain
.Common mode Gain
.3dB Bandwidth
.CMRR
.Output Swing
## Theoretical validation




