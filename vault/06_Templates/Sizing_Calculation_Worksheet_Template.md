---
type: sizing-worksheet
date: "{{date}}"
nec_edition: "2023"
tags:
  - sizing
  - unit-5
  - nec-450
---

# Sizing Calculation Worksheet — {{title}}

**Date:** {{date}} · **Student / Tech:**  
**Reference Card:** [[Sizing_Formulas_and_NEC_Tables|Sizing Formulas & NEC Tables]]

---

## System Givens
- **kVA:**  
- **Phase:** `1Φ` / `3Φ`
- **Primary Voltage & Config:**  
- **Secondary Voltage & Config:**  
- **Conductor Material & Temp Column:** `Cu / Al` · `75 °C`
- **Ambient Temp / Conduit Fill Adjustments:**  
- **Secondary Tap Length & Rule:** `≤ 10 ft (240.21(C)(2))` / `≤ 25 ft (240.21(C)(6))`

---

## Step-by-Step Sizing Table

| Step | NEC 2023 Reference | Formula / Calculation | Selected Value |
| --- | --- | --- | --- |
| **1. Primary FLA** | — | | |
| **2. Secondary FLA** | — | | |
| **3. Primary OCPD** | Table 450.3(B), 240.6(A) | | |
| **4. Primary Conductors** | 240.4, Table 310.16, 110.14(C) | | |
| **5. Secondary OCPD** | Table 450.3(B), 240.6(A) | | |
| **6. Secondary Conductors** | 240.21(C), Table 310.16 | | |
| **7. GEC (`X0` to Electrode)** | 250.30(A)(5), Table 250.66 | | |
| **8. SBJ & SSBJ** | 250.30(A)(1)–(2), Table 250.102(C)(1) | | |

---

## Verification Checks
- [ ] Secondary conductor ampacity **≥ Secondary OCPD** (no 240.4(B) next-size-up on taps!)
- [ ] If 25 ft tap (`240.21(C)(6)`), verified conductor ampacity ≥ 1/3 reflected primary OCPD
- [ ] GEC, SBJ, and SSBJ sized from **derived secondary phase conductors** (not primary!)
- [ ] Single-point `X0` bonding location specified: ________________________
