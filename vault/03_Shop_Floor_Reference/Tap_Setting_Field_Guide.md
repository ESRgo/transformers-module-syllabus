---
type: shop-floor-card
audience:
  - student
  - technician
nec_refs:
  - NEC 450.11
  - NFPA 70E
parent_unit: "[[Unit_04_Primary_Taps]]"
safety_critical: true
tags:
  - shop-floor
  - taps
  - fcan
  - fcbn
  - loto
  - safety-critical
---

# 🎛️ Tap Setting Field Guide (`FCAN` / `FCBN`)

Back to [[Shop_Floor_Hub|⚡ Shop-Floor Hub]] · Theory: [[Unit_04_Primary_Taps|Unit 4]] · Lab: [[Lab_04_Primary_Taps_and_Voltage_Measurement|Lab 4]]

> [!danger] DE-ENERGIZE FIRST!
> Dry-type distribution taps are **De-Energized Tap Changers (DETC)**. NEVER loosen or move a tap link with power on! Complete **LOTO + Live–Dead–Live** every single time.

---

## The One Rule You Cannot Forget

> [!tip] "Match the Tap to the Incoming Primary Voltage!"
> - Incoming primary is **HIGH** (secondary reads too high) → Move to a **HIGHER-voltage tap (`FCAN`: +2.5% / +5%)** → Adds primary turns → **LOWERS secondary voltage**.
> - Incoming primary is **LOW** (secondary reads too low) → Move to a **LOWER-voltage tap (`FCBN`: -2.5% / -5%)** → Removes primary turns → **RAISES secondary voltage**.

---

## Fast Prediction Formula

$$V_{s,\text{new}} = V_{p,\text{actual}} \times \frac{V_{s,\text{nameplate}}}{V_{\text{tap rated}}}$$

### Quick Lookup — 480 V Nominal Primary (`±2 × 2.5%`) → 208 V Secondary

| Measured Incoming $V_p$ | Select This Tap | Tap Label | Resulting $V_s$ (approx.) |
| :---: | :---: | :---: | :---: |
| `498 – 510 V` | **Tap 1** (`504 V`) | `+5.0%` (2 FCAN) | `~208 V` |
| `486 – 497 V` | **Tap 2** (`492 V`) | `+2.5%` (1 FCAN) | `~208 V` |
| `474 – 485 V` | **Tap 3** (`480 V`) | **`0%` Nominal** | `~208 V` |
| `462 – 473 V` | **Tap 4** (`468 V`) | `-2.5%` (1 FCBN) | `~208 V` |
| `450 – 461 V` | **Tap 5** (`456 V`) | `-5.0%` (2 FCBN) | `~208 V` |

*(Always confirm exact tap numbering on the unit's nameplate — some manufacturers number Tap 1 as highest voltage, others number differently!)*

---

## 6-Step Shop-Floor Tap-Change Checklist

1. [ ] **Measure & Log** incoming `H1–H2`, `H2–H3`, `H3–H1` and outgoing `X1–X2`, `X2–X3`, `X3–X1`, `X–X0`.
2. [ ] **Choose Target Tap** using nameplate chart and write down your **predicted** secondary voltage.
3. [ ] **De-Energize & LOTO** primary disconnect (and secondary load breaker); attach personal lock & tag.
4. [ ] **Live–Dead–Live** test on CAT III/IV meter — verify **0 V** phase-to-phase and phase-to-ground on both sides.
5. [ ] **Move Tap Links Identically on Phases A, B, and C:**
   - [ ] Phase A link moved & torqued
   - [ ] Phase B link moved & torqued
   - [ ] Phase C link moved & torqued
   - [ ] Visually verify **all 3 phases match** and zero stray nuts/washers inside enclosure.
6. [ ] **Close Cover → Remove LOTO → Supervised Re-Energize → Measure & Compare** against written prediction.
