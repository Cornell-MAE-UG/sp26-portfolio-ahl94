---
layout: project
title: Automobile Air Conditioning
description: Thermodynamics Project
image: /assets/images/images.jpg
---

## Project Objective


The objective of this project is to evaluate the
thermodynamic performance of an automobile air-conditioning
system when converting from R-134a to R-1234yf.

The redesigned system must maintain a cooling capacity of
6.50 kW, an evaporator temperature of 5°C, and a condenser
temperature of 50°C. The compressor isentropic efficiency
is assumed to remain constant at 75%.

The analysis compares operating pressures, refrigerant
mass flow rates, compressor power, cooling efficiency,
and the component modifications required to maintain
the original cooling capacity.

## System Assumptions

- Steady-state operation.
- Negligible pressure losses throughout the system.
- Saturated vapor enters the compressor.
- Saturated liquid leaves the condenser.
- Isenthalpic expansion through the expansion valve.
- Compressor isentropic efficiency of 75%.
- Negligible changes in kinetic and potential energy.

## Part A: Operating Pressures

The evaporator and condenser pressures were determined
using the R-1234yf saturation property tables at the
specified operating temperatures. These pressures were
then used to calculate the compressor pressure ratio.

<img src="{{ '/assets/images/IMG_6400.jpg' | relative_url }}" width="700">

## Part B: Thermodynamic States

The thermodynamic properties at each state were determined
using the supplied R-1234yf property tables. The ideal
compressor discharge state was determined by assuming
isentropic compression, while the actual discharge state
was calculated using the specified compressor efficiency.

| State | Pressure (bar) | Temperature (°C) | Enthalpy (kJ/kg) | Phase |
|---|---:|---:|---:|---|
| 1 | 3.731 | 5 | 366.52 | Saturated vapor |
| 2s | 13.023 | 50 | 388.59 | Saturated mixture |
| 2 | 13.023 | 53.16 | 395.94 | Superheated vapor |
| 3 | 13.023 | 50 | 269.85 | Saturated liquid |
| 4 | 3.731 | 5 | 269.85 | Saturated mixture |

| Property | Value |
|---|---:|
| Compressor inlet entropy (kJ/kg·K) | 1.5987 |
| Isentropic discharge entropy (kJ/kg·K) | 1.5987 |
| Compressor inlet specific volume (m³/kg) | 0.048235 |
| Isentropic discharge quality | 0.9722 |
| Expansion valve outlet quality | 0.3959 |

The isentropic compressor discharge state lies inside
the saturation dome, while the actual compressor
discharge state is superheated vapor.

## Part C: System Performance

Using the thermodynamic properties determined in Part B,
the refrigeration effect, required refrigerant mass flow
rate, compressor power, cooling coefficient of performance,
condenser heat-rejection rate, and compressor inlet
volumetric flow rate were calculated.

<img src="{{ '/assets/images/IMG_6401.jpg' | relative_url }}" width="700">

## Part D: Refrigerant Conversion Evaluation

The performance of the redesigned R-1234yf system was
compared against the original R-134a system under
identical cooling requirements and saturation temperatures.

| Quantity | R-134a | R-1234yf | Percent Change |
|---|---:|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 | 0.00% |
| Evaporator pressure (bar) | 3.626 | 3.731 | +2.89% |
| Condenser pressure (bar) | 13.189 | 13.023 | -1.26% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.18% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | N/A |
| Compressor power (kW) | 1.790 | 1.978 | +10.52% |
| Cooling COP | 3.630 | 3.285 | -9.49% |
| Condenser heat rejection (kW) | 8.290 | 8.478 | +2.27% |
| Compressor inlet volume flow (m³/h) | 10.190 | 11.676 | +14.58% |
| Compressor pressure ratio | 3.640 | 3.491 | -4.10% |
| Relative compressor displacement | 1.000 | 1.146 | +14.58% |
| Expansion valve outlet quality | 0.329 | 0.396 | +20.32% |

## Part E: Engineering Discussion on potential Changes

Although the cooling capacity and operating temperatures remain unchanged, the conversion from R-134a to R-1234yf requires several changes to the air-conditioning system.

The refrigeration effect decreases by 25.18%, requiring a 33.65% increase in refrigerant mass flow rate. Thus, the compressor inlet volumetric flow rate increases by 14.58%. Assuming constant rotational speed and volumetric efficiency, the compressor displacement must also increase by 14.58%.

Additionally, compressor power increases by 10.52%, resulting in a 9.49% decrease in cooling COP and a 2.27% increase in condenser heat rejection.

The expansion valve may also require recalibration or redesign to accommodate the increased mass flow rate, different operating pressures, and increased vapor quality at the evaporator inlet.



