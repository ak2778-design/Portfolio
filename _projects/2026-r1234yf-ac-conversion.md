---
layout: project
title: Automobile A/C Conversion from R-134a to R-1234yf
description: Vapor-compression cycle analysis of a refrigerant swap at fixed cooling capacity
technologies:
  - Thermodynamics
  - Property tables
  - Python
featured: true
image: /assets/images/r1234yf-cycle.png
imagealt: Pressure-enthalpy diagram of the R-1234yf refrigeration cycle between 3.73 and 13.02 bar, drawn inside the saturation dome
---

Vapor-compression cycle analysis of an automobile air-conditioning conversion from R-134a to R-1234yf at a fixed cooling capacity of Q̇<sub>e</sub> = 6.50 kW, evaporator saturation temperature T<sub>evap</sub> = 5 °C, condenser saturation temperature T<sub>cond</sub> = 50 °C, and compressor isentropic efficiency η<sub>c</sub> = 0.75.

## 1. R-1234yf Pressure Calculations

From the R-1234yf saturation property table (with the 5 °C row interpolated from adjacent saturation entries):

* **Evaporator / State 1 & State 4 absolute pressure (at 5 °C):** P<sub>1</sub> = P<sub>4</sub> = P<sub>sat</sub>(5 °C) = **3.731 bar abs**
* **Condenser / State 2s, State 2 & State 3 absolute pressure (at 50 °C):** P<sub>2</sub> = P<sub>3</sub> = P<sub>sat</sub>(50 °C) = **13.023 bar abs**
* **Pressure ratio (using absolute pressures):**

  PR = P<sub>2</sub> / P<sub>1</sub> = 13.023 bar abs / 3.731 bar abs = **3.49**

## 2. R-1234yf State Table

**Property-table interpolation and state steps:**

* **State 1 (saturated vapor at 5 °C, 3.731 bar abs):** Interpolated at T = 5 °C to give h<sub>1</sub> = h<sub>g</sub> = **366.52 kJ/kg**, s<sub>1</sub> = s<sub>g</sub> = **1.5987 kJ/(kg·K)**, and v<sub>1</sub> = v<sub>g</sub> = **0.04824 m³/kg** (with h<sub>f,5°C</sub> = 206.51 kJ/kg).
* **State 2s (isentropic compressor outlet at 13.023 bar abs, s<sub>2s</sub> = s<sub>1</sub>):** Because s<sub>1</sub> = 1.5987 kJ/(kg·K) is below the saturated vapor entropy s<sub>g,50°C</sub> = 1.6092 kJ/(kg·K), State 2s lies inside the two-phase dome at 50 °C. Interpolating/reading two-phase quality and enthalpy at 50 °C gives x<sub>2s</sub> = 0.972 and h<sub>2s</sub> = **388.59 kJ/kg** (below h<sub>g,50°C</sub> = 391.98 kJ/kg).
* **State 2 (actual compressor outlet at 13.023 bar abs, η<sub>c</sub> = 0.75):**

  h<sub>2</sub> = h<sub>1</sub> + (h<sub>2s</sub> − h<sub>1</sub>) / η<sub>c</sub> = 366.52 + (388.59 − 366.52) / 0.75 = **395.95 kJ/kg**

  Since h<sub>2</sub> > h<sub>g,50°C</sub>, the discharge is slightly superheated at T<sub>2</sub> ≈ **51 °C** (interpolated in the superheated table at ~13 bar).
* **State 3 (saturated liquid condenser outlet at 50 °C, 13.023 bar abs):** From the saturation table at 50 °C, h<sub>3</sub> = h<sub>f</sub> = **269.85 kJ/kg** and s<sub>3</sub> = s<sub>f</sub> = **1.2312 kJ/(kg·K)**.
* **State 4 (isenthalpic expansion valve outlet at 3.731 bar abs, 5 °C):** h<sub>4</sub> = h<sub>3</sub> = **269.85 kJ/kg**. Two-phase quality at 5 °C:

  x<sub>4</sub> = (h<sub>4</sub> − h<sub>f,5°C</sub>) / (h<sub>g,5°C</sub> − h<sub>f,5°C</sub>) = (269.85 − 206.51) / (366.52 − 206.51) = **0.396**

| State | Phase / Description | P (bar abs) | T (°C) | h (kJ/kg) | s (kJ/(kg·K)) | v (m³/kg) |
|---|---|---|---|---|---|---|
| 1 | Saturated vapor (compressor inlet) | 3.731 | 5 | 366.52 | 1.5987 | 0.04824 |
| 2s | Two-phase dome (isentropic outlet, x = 0.972) | 13.023 | 50 (sat.) | 388.59 | 1.5987 | – |
| 2 | Superheated vapor (actual compressor outlet) | 13.023 | ≈ 51 | 395.95 | – | – |
| 3 | Saturated liquid (condenser outlet) | 13.023 | 50 | 269.85 | 1.2312 | – |
| 4 | Two-phase mixture (expansion valve outlet, x = 0.396) | 3.731 | 5 | 269.85 | – | – |

## 3. R-1234yf Performance Calculations

For Q̇<sub>e</sub> = 6.50 kW and η<sub>c</sub> = 0.75:

* **Refrigeration effect:**

  q<sub>e</sub> = h<sub>1</sub> − h<sub>4</sub> = 366.52 − 269.85 = **96.67 kJ/kg**

* **Mass flow rate:**

  ṁ = Q̇<sub>e</sub> / q<sub>e</sub> = 6.50 kW / 96.67 kJ/kg = **0.06724 kg/s**

* **Compressor power:**

  Ẇ<sub>c</sub> = ṁ(h<sub>2</sub> − h<sub>1</sub>) = 0.067239 kg/s × (395.947 − 366.52) kJ/kg = **1.98 kW**

* **Coefficient of performance (COP):**

  COP = Q̇<sub>e</sub> / Ẇ<sub>c</sub> = 6.50 kW / 1.9786 kW = **3.29**

* **Condenser heat rejection:**

  Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ<sub>c</sub> = 6.50 kW + 1.9786 kW = **8.48 kW**

* **Compressor inlet volume flow rate:**

  V̇<sub>1</sub> = ṁv<sub>1</sub> = 0.067239 kg/s × 0.04824 m³/kg × 3600 s/h = **11.68 m³/h**

## 4. R-134a and R-1234yf Comparison Table

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar abs) | 3.626 | 3.731 | +0.105 bar (+2.9 %) |
| Condenser pressure (bar abs) | 13.189 | 13.023 | −0.166 bar (−1.3 %) |
| Pressure ratio (–) | 3.64 | 3.49 | −0.15 (−4.1 %) |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −32.53 kJ/kg (−25.2 %) |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +0.01693 kg/s (+33.6 %) |
| Compressor discharge enthalpy (kJ/kg)* | 286.22 | 395.95 | Reference-state dependent |
| Compressor power (kW) | 1.79 | 1.98 | +0.19 kW (+10.5 %) |
| Cooling COP (–) | 3.63 | 3.29 | −0.34 (−9.5 %) |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +0.19 kW (+2.3 %) |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | +1.49 m³/h (+14.6 %) |

*\*Discharge enthalpies use each refrigerant's reference state and are not directly comparable.*

## 5. Engineering Discussion of Conversion Requirements

* **Higher mass and volume flow:** R-1234yf has a 25.2 % lower refrigeration effect, requiring **33.6 % more mass flow** and **14.6 % more inlet volume flow** (11.68 m³/h vs. 10.19 m³/h, or ~18 % higher if using a ~0.0497 m³/kg superheated-table v<sub>1</sub>). At equal speed and volumetric efficiency, the compressor needs roughly **15 % larger displacement** (V<sub>d,yf</sub>/V<sub>d,134a</sub> = 1.146), so the existing compressor cannot simply be reused.
* **Expansion valve resizing/recalibration:** The expansion valve must pass 33.6 % more mass flow across a slightly smaller pressure drop (9.29 bar vs. 9.56 bar) to a higher outlet vapor quality (0.396 vs. 0.329), requiring valve resizing or recalibration.
* **Power, COP, and condenser load:** Higher mass flow increases compressor power by **10.5 %** (to 1.98 kW), lowers COP by **9.5 %** (to 3.29), and raises condenser heat rejection by **2.3 %** (to 8.48 kW), even though saturation pressures stay within ~3 % and pressure ratio drops slightly by 4.1 %.
