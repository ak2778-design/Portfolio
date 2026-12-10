---
layout: project
title: "Truss Bridge Structural Design"
description: "12 m Warren truss pedestrian bridge in A36 steel (140 kg, FS = 2.04)"
featured: true
---

## Executive Summary

This is the design of a 12.0 m span, 2.0 m high, 6-panel truss pedestrian bridge built from two parallel trusses spaced 2.0 m apart using structural steel round hollow tubes (25 × 2, 35 × 2, 40 × 2, and 45 × 2 mm). Under the 30 kN distributed pedestrian load (15 kN per truss) plus member self-weight (0.687 kN per truss), the bridge has a total structural mass of 140.0 kg (70.0 kg per truss), and it has a minimum factor of safety of 2.04 against buckling in compression members B2-B3 and B4-B5. It also limits midspan vertical deflection at joint A4 to 6.64 mm.

---

## Initial Sketch

![Initial Sketch](/Portfolio/assets/images/initial_sketch.png)

---

## Free-Body Diagrams

![Overall Free-Body Diagram](/Portfolio/assets/images/OverallFBD.png)

![Pin Free-Body Diagram 1](/Portfolio/assets/images/PinFBD1.png)

![Pin Free-Body Diagram 2](/Portfolio/assets/images/pinfbd2.png)

---

## Complete member-force analysis

![Member Force Analysis 1](/Portfolio/assets/images/MemberForceAnalysis1.png)

![Member Force Analysis 2](/Portfolio/assets/images/MemberForceAnalysis2.png)

![Member Force Analysis 12](/Portfolio/assets/images/MemberForceAnalysis12png.png)

---

## Material and cross-section selection justification with stress analysis

![Material and Cross Section 1](/Portfolio/assets/images/Material%20and%20cross%20section.png)

![Material and Cross Section 2](/Portfolio/assets/images/Material%20and%20cross%20section2.png)

![Material and Cross Section 3](/Portfolio/assets/images/Material%20and%20cross%20section3.png)

---

## Vertical deflection calculation

![Vertical Deflection](/Portfolio/assets/images/Vertical%20Deflection.png)

---

## Total structural mass calculation

- **Single truss mass ($m = \rho A L$, $\rho = 7850\text{ kg/m}^3$):** **70.0 kg** (weight $= 0.687\text{ kN}$)
- **Total bridge mass (two parallel trusses):** **140.0 kg** (excluding deck, bracing, and connection hardware)

### Engineering recommendations

- Add lateral cross-bracing along the top chord to prevent out-of-plane buckling.
- Design real joints and include deck and railing weights plus pedestrian vibration checks.
```[cite: 1, 2, 3, 5, 7, 8]
